### Общие сведения

SubNavigator - это аддон для [Vaadin 7](https://vaadin.com/), расширяющий возможности стандартного объекта [Navigator](https://vaadin.com/book/-/page/advanced.navigator.html) и позволяющий легче организовать иерархическую многоуровневую структуру vaadin-приложения и подружить его с закладками браузера, историей, навигацией Вперёд/Назад, и т.д.

### Проблема

Стандартный [Navigator](https://vaadin.com/book/-/page/advanced.navigator.html) позволяет регистрировать объекты View на определенный URI Fragment и при обращении пользователя к необходимому URL-адресу вызывать enter()-метод у соответствующего View. Всё хорошо, пока не появляется необходимость организовать вложенные View. [Navigator](https://vaadin.com/book/-/page/advanced.navigator.html) позволяет передать в View.enter() какие-то параметры, т.е. можно несложно организовать двойную иерархию, скажем /main/view1 и /main/view2. Для большей вложенности потребуются дополнительные действия.

### Решение

[SubNavigator](https://github.com/indvd00m/vaadin-sub-navigator/blob/master/sub-navigator-api/src/main/java/com/indvd00m/vaadin/navigator/api/ISubNavigator.java) позволяет явно указать иерархию объектов и при переходе пользователя с одного адреса (URI Fragment'а, если точнее) на другой уведомлять соответствующие объекты о необходимости очистить/обновить данные в той очерёдности, в какой они находятся в иерархии.

### Описание

