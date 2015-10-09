## Declare global variable

**C\#**

> NiL.JS.Core.Context.GlobalContext.DefineVariable("flag").Assign(true);

**JavaScript**

> console.log(flag); // true

> console.log(typeof flag); // boolean

## Declaring global function

**C\#**

> NiL.JS.Core.Context.GlobalContext.DefineVariable("alert").Assign(new ExternalFunction((thisBind, arguments) => {

> System.Windows.Forms.MessageBox.Show(arguments[0].ToString()); 

> return JSObject.Undefined; // or null

> }));

**JavaScript**

> alert("Hello!");

## Call JS-function from C\# 

**C\#**

> var script = new Script("function message(){ return 'Hello, world!'; }");

> var messageFn = script.Context.GetVariable("message").Value as NiL.JS.BaseLibrary.Function;

> System.Windows.Forms.MessageBox.Show(messageFn.Invoke(null).ToString());

**With parameters**

> var script = new Script("function add(a, b){ return a + b; }");

> var addFn = script.Context.GetVariable("add").Value as NiL.JS.BaseLibrary.Function;

> System.Windows.Forms.MessageBox.Show(addFn.Invoke(new NiL.JS.Core.Arguments { 1, 2 }).ToString());

## Access to fields

**C\#**

> var script = new Script("function wrap(value){ return { value : value }; }");

> var wrapFn = script.Context.GetVariable("wrap").Value as NiL.JS.BaseLibrary.Function;

> System.Windows.Forms.MessageBox.Show(wrapFn.Invoke(new NiL.JS.Core.Arguments { "Hello" }).GetMember("value").ToString());

## Proxy native object to JS-environment

**As parameter**

**C\#**

> var script = new Script("function unwrap(value){ return value.Value; }"); // Fields, Properties, Methods and Events are available directly, without extra syntax

> var unwrapFn = script.Context.GetVariable("unwrap").Value as NiL.JS.BaseLibrary.Function;

> System.Windows.Forms.MessageBox.Show(unwrapFn.Invoke(new NiL.JS.Core.Arguments { new JSObject(new { Value = "Hello" }) }).ToString());

**As constructor**

**C\#**

> var script = new Script("Form().ShowDialog()");

> script.Context.AttachModule(typeof(System.Windows.Forms.Form));

> script.Invoke();

**C\#**

> var script = new Script("Console.WriteLine('Hello')"); // Static members available too

> script.Context.AttachModule(typeof(System.Console));

> script.Invoke();

**Array**

**C\#**

> var script = new Script(@"function add(array){`

> var res = 0;

> for (var i = array.Length; i--;) res += array.Get(i);

> return res;

> }");

> var addFn = script.Context.GetVariable("add").Value as NiL.JS.BaseLibrary.Function;

> System.Windows.Forms.MessageBox.Show(addFn.Invoke(new NiL.JS.Core.Arguments { NiL.JS.Core.TypeProxing.TypeProxy.Proxy(new[]{1,2,3,4}) }).ToString());

## Create delegate for JS-function

> var script = new Script("function add(a, b, c){ return a + b + c; }");

> var addFn = (Func\<int, int, int, int\>)(script.Context.GetVariable("add").Value as NiL.JS.Core.BaseTypes.Function).MakeDelegate(typeof(Func\<int, int, int, int\>));

> System.Windows.Forms.MessageBox.Show(addFn(1, 2, 3).ToString());

## Add you own syntax extension (Dev brunch only)

**Declare class of your statement** 
>        [CustomCodeFragment]
>        public sealed class UsingStatement : NiL.JS.Core.CodeNode
>        {
>            private string namespaceName;
>            private string aliasName;
>
>            public UsingStatement(string namespaceName, string aliasName)
>            {
>                this.namespaceName = namespaceName;
>                this.aliasName = aliasName;
>            }
>
>            public static bool Validate(string code, int position)
>            {
>                return Parser.Validate(code, "using", position);
>            }
>
>            public static ParseResult Parse(ParsingState state, ref int position)
>            {
>                if (!Parser.Validate(state.Code, "using", ref position))
>                    return new ParseResult();
>
>                while (char.IsWhiteSpace(state.Code, position))
>                    position++;
>
>                int start = position;
>                while (Parser.ValidateName(state.Code, ref position) && state.Code[position] == '.')
>                    position++;
>
>                if (state.Code[position] != ' ')
>                {
>                    throw new JSException(new SyntaxError("Unexpected char at " + CodeCoordinates.FromTextPosition(state.Code, position, 0)));
>                }
>
>                var namespaceName = state.Code.Substring(start, position - start);
>
>                while (char.IsWhiteSpace(state.Code, position))
>                    position++;
>
>                if (!Parser.Validate(state.Code, "as", ref position))
>                {
>                    throw new JSException(new SyntaxError("Expected \"as\" at " + CodeCoordinates.FromTextPosition(state.Code, position, 2)));
>                }
>
>                while (char.IsWhiteSpace(state.Code, position))
>                    position++;
>
>                start = position;
>                if (!Parser.ValidateName(state.Code, ref position))
>                {
>                    throw new JSException(new SyntaxError("Expected identifier name at " + CodeCoordinates.FromTextPosition(state.Code, position, 0)));
>                }
>
>                var aliasName = state.Code.Substring(start, position - start);
>
>                while (char.IsWhiteSpace(state.Code, position))
>                    position++;
>
>                if (state.Code[position] != ';')
>                {
>                    throw new JSException(new SyntaxError("Expected \";\" at " + CodeCoordinates.FromTextPosition(state.Code, position, 1)));
>                }
>
>                return new ParseResult(true, new UsingStatement(namespaceName, aliasName));
>            }
>
>            protected override JSValue Evaluate(Context context)
>            {
>                context.DefineVariable(aliasName).Assign(new NamespaceProvider(namespaceName));
>                return null;
>            }
>        }

**Attach it** 
> Parser.DefineCustomCodeFragment(typeof(UsingStatement));

**Use it** 
> using System.Windows.Forms as forms;
>
> forms.Form().ShowDialog();