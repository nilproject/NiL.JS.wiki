[Draft]

* Added new level of value types - JSValue. This type can contains primitive values only (Boolean, Number, String, Symbol, undefined and null).

* Class Script renamed to Module. It is part of implementation of import and export (TODO).

* Module.Invoke() renamed to Run().

* Methods GetMember(...), SetMember(...) and DeleteMember(...) renamed to (Get/Set/Delete)Property(...).

* JSValue (JSObject) implements IEnumerable < KeyValuePair < string, JSValue > > instead of IEnumerable < string >

* Instead of method TypeProxy.Proxy(...) added two methods: JSValue.Marshal(...) and JSValue.Wrap(...).

* IsExists renamed to Exists.

* IsDefined renamed to Defined.

* JSValue.As < T >(...) now extension. Implemented in namespace NiL.JS.Extensions.

* All implementations of nodes of code renamed.

* StringMap2 renamed to StringMap.

* NiL.JS.Core.TypeProxing renamed to NiL.JS.Core.Interop.

* JSValue.Marshal (equivalent of TypeProxy.Proxy(...)) creates NativeList for all types which implements IList. Use JSValue.Wrap(...) if it is not necessary.

* JSValueType.Int renamed to Integer, also Bool to Boolean.