# Repository

## Example
```
class UserRepository extends Repository<User, UserBean, UserApiProvider> {
  @override
  User mapItem(Map<String, dynamic> json) => User.fromJSON(json);
}
```