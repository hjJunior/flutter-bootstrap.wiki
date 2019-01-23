# Adapting Models 

It's important to know that this lib use Jaguar ORM, so with this in your mind we can go ahead.

## The Model
If you already familiar with Jaguar ORM this will be easy, its just question to change extends classes, but I'll give an example of model

Well, your model now will extends our ModelRestify (`package:flutter_bootstrap/models/restify.dart`)

```
import 'package:flutter_bootstrap/models/restify.dart';
import 'package:flutter_bootstrap/models/searchable.dart';
import 'package:jaguar_orm/jaguar_orm.dart';
import 'package:jaguar_query/jaguar_query.dart';

class User extends ModelRestify {
  User();
  User.make(this.id, this.name);

  @PrimaryKey(auto: true)
  int id;

  @Column(isNullable: false)
  String name
}
```

When you extends abstract `ModelRestify`you will be supposed to implement this following getters

- **restifyResourceUrl** Relative url to access the resource on API
- **searchElement** A Widget that Will be built on search (opticional, you can return null if won't use Search Pages)

### Implementing 
Starting from `restifyResourceUrl` it should to return a String with relative and not **absolute** path, we'll see more details about to config full path from **dependency injector**

`searchElement` there is a little **restrictions**, if you will use it, you can't import the package `package:flutter/material.dart` instead of this you will need to create your Widget in another file and on your model you will import it and use this following trick

```import 'package:flutter/widgets.dart' show Widget;```

```
  @override
  String get restifyResourceUrl => '/api/v1/users';

  @override
  Widget get searchElement => UserItem(this);
```

### Building UserItem

`UserItem` is the widget we built in another screen, it will receive our class on constructor, just a basic example

```
class UserItem extends StatelessWidget {
  UserItem(this.user);

  final User user;

  @override
  Widget build(BuildContext context) {
    return ListTile(
      title: Text(user.name),
    );
  }
}
```

### Important
If you don't import just `Widget` you will got a problems to compile saying about annotations

```error: The name 'Column' is defined in the libraries 'package:flutter/src/widgets/basic.dart' and 'package:jaguar_orm/src/annotations/annotations.dart'. (ambiguous_import at ...)```

## The Bean
Similar with model, the difference is you will extend `BeanSearchable` instead `Bean` so this abstract class is generic and you need to inform a Model that extends `ModelRestify`

Now you just need to implement `fetchSearch`, you can do at your way (since you don't change the method name and attributes), at this case we used a basic search using `LIKE` operator
```
@GenBean()
class UserBean extends BeanSearchable<User> with _UserBean {
  UserBean(Adapter adapter) : super(adapter);

  final String tableName = 'users';

  @override
  Future<List<User>> fetchSearch(String search) =>
    findWhere(this.name.like("%$search%"));
}
```

After all, you classes will look like:

![](https://i.imgur.com/SEh1Zih.png)