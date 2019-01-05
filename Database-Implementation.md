This database implementation helps to interact with the built-in SQLite database easily.
First, make a table model.
# TodaTable model
- has three columns for category, name and completed status
- noteby all columns are static fields and initialized in static block
```java
package me.dev4vin.samplepromiseapp.data.db;

import android.content.ContentValues;
import android.database.Cursor;

import me.dev4vin.samplepromiseapp.models.Todo;
import me.yoctopus.data.db.Column;
import me.yoctopus.data.db.Model;
import me.yoctopus.model.List;

public class TodoTable extends Model<Todo> {

  private static final String tableName = "a";

  public static Column<String> category, name;
  public static Column<Integer> completed;

  static {
    category = new Column<>("a", Column.Type.TEXT.NOT_NULL(), 1);
    name = new Column<>("b", Column.Type.TEXT.NOT_NULL(), 2);
    completed = new Column<>("c", Column.Type.INTEGER.DEFAULT(0), 3);
  }
  @Override
  public List<Column> getColumns() {
    List<Column> columns = new List<>();
    columns.add(category);
    columns.add(name);
    columns.add(completed);
    return columns;
  }

  @Override
  public String getName() {
    return tableName;
  }

  @Override
  public ContentValues get(Todo todo) {
    ContentValues values = new ContentValues();
    values.put(category.getName(), todo.category());
    values.put(name.getName(), todo.name());
    values.put(completed.getName(), todo.completed() ? 1 : 0);
    return values;
  }

  @Override
  public Todo from(Cursor cursor) {
    return new Todo().category(cursor.getString(category.getIndex(cursor)))
        .name(cursor.getString(name.getIndex(cursor)))
        .completed(cursor.getInt(completed.getIndex(cursor)) == 1);
  }
}

```
Secondly, register it with your database.
# AppDatabase
- extends the base FastDB class
- registeres all tables in ```tables()``` method for creation and upgrading of database
- noteby all tables are static and initialized in static block
- its recommended to keep only a single instance of this class.
- all the crud methods are implemented so no need of writing queries, in cases when a custom query is required, use the built in query builder

```java
package me.dev4vin.samplepromiseapp.data.db;

import android.database.Cursor;
import android.database.sqlite.SQLiteDatabase;

import me.dev4vin.samplepromiseapp.models.Todo;
import me.yoctopus.Promise;
import me.yoctopus.data.db.Corrupt;
import me.yoctopus.data.db.FastDB;
import me.yoctopus.data.db.Table;
import me.yoctopus.data.db.query.QueryBuilder;
import me.yoctopus.data.log.LogUtil;
import me.yoctopus.model.List;
import me.yoctopus.model.Message;
import me.yoctopus.model.SList;

public class AppDatabase extends FastDB {

  private static final String DB_NAME = "a";
  private static final int DB_VERSION = 1;
  public static final String SENDER_TAG = "App_Database";
  private final String TAG = LogUtil.makeTag(AppDatabase.class);
  private static AppDatabase instance;

  private static TodoTable todoTable;

  static {
    todoTable = new TodoTable();
  }

  private AppDatabase() {
    super(DB_NAME, DB_VERSION, new Corrupt() {
      @Override
      public void onCorrupt() {
        Promise.instance().send(new Message(SENDER_TAG, "Database is corrupted"));
      }
    });
  }

  /**
   * check if the database should be upgraded
   * @param database to be upgraded
   * @param oldVersion current database version
   * @param newVersion new database version
   * @return true if to be upgraded or false
   */
  @Override
  public boolean shouldUpgrade(SQLiteDatabase database, int oldVersion, int newVersion) {
    return newVersion > oldVersion;
  }

  /**All tables must be registered here
   * @return the list of tables to be created by fast db
   */
  @Override
  public List<Table<?, SQLiteDatabase>> tables() {
    List<Table<?, SQLiteDatabase>> tables = new List<>();
    tables.addAll(List.fromArray(
        todoTable
    ));
    return tables;
  }

  /**
   * @param skip records to skip
   * @param limit records to take
   * @return a list of todos
   */
  public List<Todo> todos(int skip, int limit) {
    List<Todo> todos = new List<>();
    Cursor cursor = query(new QueryBuilder().from(todoTable).skip(skip).take(limit));
    while (cursor.moveToNext()) todos.add(todoTable.from(cursor));
    return todos;
  }

  /**
   * @param category todo category
   * @return a list of todos matching this category
   */
  public List<Todo> todos(String category) {
    return readAll(todoTable, TodoTable.category.with(category));
  }

  /**
   * @param todos to be saved
   * @return true if all todos are saved
   */
  public boolean saveTodos(List<Todo> todos) {
    return save(new SList(todos), todoTable);
  }

  public long addTodo(Todo todo) {
    return save(todo, todoTable);
  }

  public boolean updateTodo(Todo todo) {
    return update(todo, todoTable);
  }

  public boolean deleteTodo(Todo todo) {
    return delete(todoTable, todo);
  }

  public boolean clearTodos() {
    return delete(todoTable);
  }

  public static AppDatabase instance() {
    if (instance == null) instance = new AppDatabase();
    return instance;
  }
}

```
