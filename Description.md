### General Information

SubNavigator - is an addon for [Vaadin 7] (https://vaadin.com/), extends the capabilities of the standard object [Navigator] (https://vaadin.com/book/-/page/advanced.navigator.html) and allows easier to organize a hierarchical multilevel structure of vaadin-application with support of browser bookmarks, navigation history, Forward/Back buttons, etc.

Standard [Navigator] (https://vaadin.com/book/-/page/advanced.navigator.html) allows you to register for a specific View object URI Fragment and when the user accesses the required URL-address Navigator call `enter()`-method from the corresponding View. All is well until there is a need to organize a sub-View. [Navigator] (https://vaadin.com/book/-/page/advanced.navigator.html) allows you to pass in `View.enter()` any parameters, ie, can be easy to arrange double hierarchy, /main/view1 and /main/view2 for example. For large investments it will require additional action.

[SubNavigator](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/ISubNavigator.java) allows you to explicitly specify a hierarchy of objects, and when the user moves from one address (URI Fragment'a, to be precise) to another SubNavigator will notify the appropriate objects on the need to clean/refresh the data in that prioritization as they are in the hierarchy.

### Description

Two basic inetrfaces in [SubNavigator](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/ISubNavigator.java) - is a [ISubView](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/view/ISubView.java) and [ISubContainer](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/view/ISubContainer.java).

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
As you can see, `ISubContainer` is a container, and generally can contain any other` ISubContainer`, or `ISubView`. Consider an example where the address `#!/path1/path2/path3` need to display some data. Here `path1` and `path2` - are heirs `ISubContainer`, `path3` can be either `ISubView` or `ISubContainer`. The method `getRelativePath()` of these objects determine their relative path `path1`, `path2`, `path3`. `path1` is a root element which contains other elements. For example, `path1` - it could be `Panel` element with nested `TabSheet`, `path2` - Tab, `path3` - `VerticalLayout`. An example of the implementation of the element at `path3`:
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

**Views registering.** To define the object tree in the application it can be used `addView (ISubContainer container, ISubView view)`-method from [ISubNavigator](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/ISubNavigator.java) interface:
```
// registering views
ISubNavigator subNavigator = new SubNavigator(ui, path1View); // path1View - root view
subNavigator.addView(path1View, path2View); // path2View contained in path1View
subNavigator.addView(path2View, path3View);
subNavigator.addView(path1View, path4View);
subNavigator.addView(path4View, path5View);
```

**Situation 1** - a user for the first time passed the link to the application. For each object from the root to the last (`path1`,` path2`, `path3`) SubNavigator will invoke methods `build()` (for `ISubView`) and `setSelectedView (ISubView view)` (for `ISubContainer`), starting from the root:
```
// navigating to #!/path1/path2/path3
path1View.build()
path1View.setSelectedView(path2View)
path2View.build()
path2View.setSelectedView(path3View)
path3View.build()
```

**Situation 2** - user from the address `#!/path1/path2/path3` moves to address `#!/path1/path4/path5`. For objects with relative path `path3` and `path2` SubNavigator call methods `clean()` and `deselectView(ISubView view)`, then for objects with path `path4` and` path5` call methods `build()` and `setSelectedView(ISubView view ) `:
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
In addition to the static method of view registration (`ISubNavigator.addView`), you can use  [ISubDynamicContainer](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/view/ISubDynamicContainer.java):
```
public interface ISubDynamicContainer extends ISubContainer {
	ISubView createView(String viewPathAndParameters);
}
```
This container, which can create a nested `ISubView` without special registration. If in the previous example, the path `#!/path1/path2/path3` `path3` is `ISubDynamicContainer`, navigating to `#!/path1/path2/path3/123` will cause of calling method `createView("123")`. Dynamic containers can contain other dynamic containers.

### Exceptions handling

To catch errors you can implement [ISubErrorContainer](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/view/ISubErrorContainer.java):
```
public interface ISubErrorContainer extends ISubContainer {
	ISubView createErrorView(String viewPath, String errorPath);
	ISubView createErrorView(String viewPath, Throwable t);
}
```
Method `createErrorView(String viewPath, String errorPath)` will be called if the `SubNavigator` could not find any data at the entered by user address. For example if the user enter a non-existent path `#!/path1/path9/path12` and` path1` implements `ISubErrorContainer`, SubNavigator call `createErrorView("error", "path1 / path9 / path12")`-method. "error" is a relative path to display the created object `ISubView`, ie it will be located at the `#!/path1/error`.

Метод `createErrorView(String viewPath, Throwable t)` будет вызван, если при переходе пользователя была выброшена ошибка при построении дерева.
Method `createErrorView(String viewPath, Throwable t)` will be called if application throw error in tree build phase.

### Page title
Для вывода иерархического заголовка страницы (например "Page1 - Inner Page2 - Inner Page3") можно унаследоваться от интерфейса [ISubTitled](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/view/ISubTitled.java):
To display hierarchical page title (eg "Page1 - Inner Page2 - Inner Page3") you can implement interface [ISubTitled](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/view/ISubTitled.java):
```
public interface ISubTitled {
	String getRelativeTitle();
}
```
To enable this feature, use the `ISubNavigator.setEnabledSubTitles (true)`-method.