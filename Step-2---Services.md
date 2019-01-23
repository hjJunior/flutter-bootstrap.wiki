# Adapting your Services
We created a class `ApiService` that helps you fetch data from your API 

## Using it
First, you need to import the class ApiService and your Model (ModelRestify)

```
import 'package:flutter_bootstrap/services/api_service.dart';
import '../models/user.dart';
```
Now, create your class based on `ApiService<YOUR_MODEL>` and on Constructor pass a instance of your model

```
class UserApiProvider extends ApiService<User> {
  UserApiProvider() : super(User());
}
```

## Customise
By default at this momment this class just wrap 2 methods, `fetch` and `fetchAll`, if you need you can add more methods like `delete` or anything you need

Use this on your code to inject dependency that you need
```
  static Injector _injector = Injector.getInjector();
  final Client _client = _injector.get<Client>();
  final FlutterSecureStorage _secureStorage =_injector.get<FlutterSecureStorage>();
```

You can use a file where there is constants that will used to load data from Flutter Secure Storage

```
import 'package:flutter_bootstrap/consts.dart';
```

## How it works?
ApiService generic class require to be a ModelRestify, so at this way we can access `restifyResourceUrl` from your instance, and use to request it

1. Inject dependecy of Http Client, Flutter Secure Storage
2. Prepare a Http request using JWT token saved on Segure Storage (You can use the consts to save your token) on path of following `restifyResourceUrl`
3. Do the request

Eg: 
- for `fetchAll` the full url `$base/$restifyResourceUrl`
- for `fetch` the full url `$base/$restifyResourceUrl/$id`