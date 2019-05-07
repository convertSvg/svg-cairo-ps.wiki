C++ Addons 的机制 js 和 c++ 互相调用，传递参数或返回结果，需要做类型转换 `js -> v8 、v8 -> C、V8-> js`

```c++
#include <node.h>
#include <v8.h>

static void GetArguments(const FunctionCallbackInfo<Value>& args) {
    Isolate* isolate = args.GetIsolate();
    Isolate* isolate = args.GetIsolate();

    // js -> v8 String、Number、Array、Boolean、Object
    Local<String> string = Local<String>::Cast(args[0]);
    Local<Number> number = Local<Number>::Cast(args[0]);
    Local<Boolean> boolean = Local<Boolean>::Cast(args[0]);
    Local<Array> array = Local<Array>::Cast(args[0]);
    Local<Object> object = Local<Object>::Cast(args[0]);

    // v8 -> c++ String、Number、Array、struct
    const char *type = string.data();
    int num = number->NumberValue();
    int len = array->Length();
    double arr [len];
    for(int i = 0 ; i < len; i++ ) {
      double dp = array->Get(i)->NumberValue();
      arr[i] = dp;
    }
    struct Books {
      char  title[50];
      char  author[50];
      char  subject[100];
      int   book_id;
    }
    Books Book1;
    strcpy( Book1.title, type);

    // assignment
    array->Set(0, Number::New(isolate, 1));
    object->Set(String::NewFromUtf8(isolate, "arg5"), string);

    // v8 -> js String、Number、Array
    String::Utf8Value value(isolate, string);
    std::string stssr(*value, value.length());
    args.GetReturnValue().Set(String::NewFromUtf8(isolate, str.data()));
    args.GetReturnValue().Set(boolean);
    args.GetReturnValue().Set(array);
    args.GetReturnValue().Set(object);
}

```



深入参考：

[v8 文档](https://v8docs.nodesource.com/node-10.6/d9/d29/classv8_1_1_number.html#a968d42d5659e1ae200e249f0a9b52f57)

[Node.js 和 C++ 之间的类型转换](http://taobaofed.org/blog/2016/09/20/type-casts-between-node-and-cpp/)

[NodeJS - V8和JS的参数类型转换](https://blog.csdn.net/youth0532/article/details/74721247)

[基于V8引擎的C++和JS的相互交互](https://blog.csdn.net/xuehaiwuya_1/article/details/38406455)