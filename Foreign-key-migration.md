####This feature is under the _feature/foreign-key-migration_ branch.

The foreign keys will be added to your MySQL database automatically for any model that uses a "belongTo" relation.

You can however choose whether the database should cascade deletes or just set the foreign key to null on delete:
```
{
  "name": "Task",
  "base": "PersistedModel",
  "relations": {
    "user": {
      "type": "belongsTo",
      "model": "User",
      "foreignKey": "userId",
      "cascadeDelete": true
    }
  }
}
```
This is in a Task model, thus if a user is deleted all tasks associated with the user will be deleted.

If `"cascadeDelete"` is not set or false, the Task userId will be set to null.