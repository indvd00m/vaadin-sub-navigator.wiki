### General Information

SubNavigator - is an addon for [Vaadin 7] (https://vaadin.com/), extends the capabilities of the standard object [Navigator] (https://vaadin.com/book/-/page/advanced.navigator.html) and allows easier to organize a hierarchical multilevel structure of vaadin-application with support of browser bookmarks, navigation history, Forward/Back buttons, etc.

Standard [Navigator] (https://vaadin.com/book/-/page/advanced.navigator.html) allows you to register for a specific View object URI Fragment and when the user accesses the required URL-address Navigator call `enter()`-method from the corresponding View. All is well until there is a need to organize a sub-View. [Navigator] (https://vaadin.com/book/-/page/advanced.navigator.html) allows you to pass in `View.enter()` any parameters, ie, can be easy to arrange double hierarchy, /main/view1 and /main/view2 for example. For large investments it will require additional action.

[SubNavigator](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/ISubNavigator.java) allows you to explicitly specify a hierarchy of objects, and when the user moves from one address (URI Fragment'a, to be precise) to another SubNavigator will notify the appropriate objects on the need to clean/refresh the data in that prioritization as they are in the hierarchy.

### Описание

Два основных интерфейса в [SubNavigator](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/ISubNavigator.java) - это [ISubView](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/view/ISubView.java) и [ISubContainer](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/view/ISubContainer.java).

```
public interface ISubView extends Component {
	String getRelativePath();
	void clean();
	void build();
}
```
```
public interface ISubContainer extends ISubView {
	ISubView getSelectedView();
	void setSelectedView(ISubView view);
	void deselectView(ISubView view);
}
```
Как видно, `ISubContainer` является контейнером и в общем случае может содержать в себе либо другие `ISubContainer`, либо `ISubView`. Рассмотрим пример, когда по адресу `#!/path1/path2/path3` нужно отобразить какие-то данные. Здесь `path1` и  `path2` - будут наследниками `ISubContainer`, `path3` может быть как `ISubView`, так и `ISubContainer`. Методом `getRelativePath()` эти объекты определяют свой относительный путь `path1`, `path2`, `path3`. Корневой элемент `path1` всегда один и содержит в себе дерево остальных элементов. Для примера, `path1` - это может быть наследник `Panel` с элементом `TabSheet`, `path2` - Tab, `path3` - `VerticalLayout`. Пример реализации элемента по адресу `path3`:
```
public class SubView3 extends VerticalLayout implements ISubView {

	@Override
	public String getRelativePath() {
		return "path3";
	}

	@Override
	public void clean() {
		removeAllComponents();
	}

	@Override
	public void build() {
		addComponent(new Label("Hello, world!"));
	}

}
```

**Регистрация объектов.** Для задания дерева объектов в приложении используется метод `addView(ISubContainer container, ISubView view)` интерфейса [ISubNavigator](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/ISubNavigator.java):
```
// registering views
ISubNavigator subNavigator = new SubNavigator(ui, path1View); // path1View - root view
subNavigator.addView(path1View, path2View); // path2View contained in path1View
subNavigator.addView(path2View, path3View);
subNavigator.addView(path1View, path4View);
subNavigator.addView(path4View, path5View);
```

**Ситуация 1** - пользователь в первый раз перешёл по ссылке в приложение. Для каждого объекта от корневого до последнего (`path1`, `path2`, `path3`) SubNavigator поочерёдно вызовет методы `build()` (для `ISubView`) и `setSelectedView(ISubView view)` (для `ISubContainer`), начиная с корневого:
```
// navigating to #!/path1/path2/path3
path1View.build()
path1View.setSelectedView(path2View)
path2View.build()
path2View.setSelectedView(path3View)
path3View.build()
```

**Ситуация 2** - пользователь с адреса `#!/path1/path2/path3` переходит на адрес `#!/path1/path4/path5`. Для объектов по относительным адресам `path3` и `path2` SubNavigator вызовет методы `clean()` и `deselectView(ISubView view)`, затем для `path4` и `path5` - `build()` и `setSelectedView(ISubView view)`:
```
// navigating from #!/path1/path2/path3 to #!/path1/path4/path5
path3View.clean()
path2View.deselectView(path3View)
path2View.clean()
path1View.deselectView(path2View)
path1View.setSelectedView(path4View)
path4View.build()
path4View.setSelectedView(path5View)
path5View.build()
```

### Динамические контейнеры
Кроме статической регистрации методом `ISubNavigator.addView` можно использовать [ISubDynamicContainer](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/view/ISubDynamicContainer.java):
```
public interface ISubDynamicContainer extends ISubContainer {
	ISubView createView(String viewPathAndParameters);
}
```
Это контейнер, который может создавать вложенный элемент `ISubView` без его специальной регистрации. Если в предыдущем примере по пути `#!/path1/path2/path3` `path3` это `ISubDynamicContainer`, то после перехода по ссылке `#!/path1/path2/path3/123` у объекта `path3` будет вызван метод `createView("123")`. Динамические контейнеры могут содержать в себе другие динамические контейнеры.

### Перехват ошибок
Для перехвата ошибок можно унаследоваться от [ISubErrorContainer](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/view/ISubErrorContainer.java):
```
public interface ISubErrorContainer extends ISubContainer {
	ISubView createErrorView(String viewPath, String errorPath);
	ISubView createErrorView(String viewPath, Throwable t);
}
```
Метод `createErrorView(String viewPath, String errorPath)` будет вызван, если `SubNavigator` не смог найти по введённому пользователем адресу никаких данных. Если например пользователь перешел по несуществующему пути `#!/path1/path9/path12` и `path1` реализует `ISubErrorContainer`, у него будет вызван метод `createErrorView("error", "path1/path9/path12")`. Здесь "error" это относительный путь для вывода созданного объекта `ISubView`, т.е. он будет находится по адресу `#!/path1/error`.

Метод `createErrorView(String viewPath, Throwable t)` будет вызван, если при переходе пользователя была выброшена ошибка при построении дерева.

### Заголовок приложения
Для вывода иерархического заголовка страницы (например "Page1 - Inner Page2 - Inner Page3") можно унаследоваться от интерфейса [ISubTitled](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/view/ISubTitled.java):
```
public interface ISubTitled {
	String getRelativeTitle();
}
```
Для того чтобы включить эту возможность, используйте метод `ISubNavigator.setEnabledSubTitles(true)`.