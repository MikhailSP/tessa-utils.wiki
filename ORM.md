
#### Для генерации классов необходимо
1. Экспортировать схему данных с помощью TessaAdmin в папку Configuration\Scheme проекта;
2. Запустить скрипт New-TessaSchemeClasses.ps1. Скрипт сгенерирует нужные классы в Tessa.Extensions.Shared\Generated\Tables.

При реальном использовании на проекте необходимо поправить $SchemeFolder и $OutputBaseFolder скрипт New-TessaSchemeClasses.ps1 так, чтобы они смотрели на папки реального проекта.
Также потребуется в папку $OutputBaseFolder скопировать содержимое Tessa.Extensions.Shared.

### Использование SelectBuilder и UpdateBuilder из сгенерированных классов для запросов к БД

#### Получение всех персональных ролей в виде списка объектов типа PesonalRoleClass 
```c#
var allPersonalRoles=PersonalRolesClass.SelectBuilder(dbScope)
                    .ExecuteList();
```

#### Получение списка пользователей с фамилией Иванов. В объектах будут заполнены только поля ID и Name
```c#
var ivanovs=PersonalRolesClass.SelectBuilder(dbScope)
                    .Select(PersonalRoles.ID, PersonalRoles.Name)
                    .WhereEq(PersonalRoles.LastName, "Иванов")
                    .ExecuteList();
```

#### Обновление фамилии и отчества пользователей с именем "Петр"
```c#
var updatedColumnsCount = PersonalRolesClass.UpdateBuilder(dbScope)
                            .Set(PersonalRoles.LastName, "Петров")
                            .Set(PersonalRoles.MiddleName, "Петрович")
                            .WhereEq(PersonalRoles.FirstName, "Петр")
                            .Update();
    
```

### Использование методов расширения карточки из CardExtensions.cs

#### Получение имени пользователя из загруженной карточки.  

```c#
var name=card.GetSectionValueOrNull(PersonalRoles.Name);
```

#### Получение значения из карточки или БД. 

Метод удобно использовать, например, в StoreExtension, когда в карточке видна только дельта и приходится вручную собирать измененные значения из карточки и неизмененные из БД.

```c#
var name=GetSectionValueFromCardOrDbOrNull(PersonalRoles.Name);
```

#### Получение количества файлов, которые будут доступны после сохранения карточки (мерж количества файлов в карточке и БД)
```c#
var filesCount=card.GetFilesCountInDB(context.DbScope);
```

#### Заполнение поля карточки
```c#
card.FillSection(PersonalRoles.FirstName,"Иван");
```

У метода есть перегруженный вариант для одновременного заполнения нескольких полей.

Также доступен метод "тихого" заполнения - FillSectionSilently. Он выполняет RemoveChanges после изменения. 

#### Копирование секции одной карточки в другую за исключением набора полей
```c#
sourceCard.CopySection(targetCard,PersonalRoles.ID,PersonalRoles.Login);
```

Также есть метод копирования только нескольких полей или таблицы из секции другой карточки - CopyFieldsFrom / CopyTable

#### Больше вариантов вызова можно посмотреть в комментарии к методам классов SelectBuilder, UpdateBuilder и CardExtensions.

### IntelliSense подсказывает доступные поля. 
Например, не получится по ошибке запросить PersonalRoles.Account, т.к. такого поля нет в схеме данных, но есть PersonalRoles.Login.

Все доступные поля имеют комментарии, которые берутся из схемы БД. Например, вызвав подсказку по PersonalRoles.Login прямо в коде можно увидеть, что 
- описание поля: "Логин пользователя или имя доменного аккаунта";
  
- физическая колонка; 

- тип String(256) Null;

- ID, библиотеку и прочие параметры поля.

Nullable поля классов генерируются в виде T? для исключения ошибок неинициализации всех нужны полей в коде.  [C#8. Типы, допускающие значение NULL](https://docs.microsoft.com/ru-ru/dotnet/csharp/language-reference/builtin-types/nullable-reference-types)



### В документации пока описана только часть функционала. Документация дополняется.