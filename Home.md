Welcome to the Wpf.PdfAuthorVerifier wiki!

Application checking all PDF files are display information about creator (author).

**#1 -- Possible issue -- name of author not removed**

**#2 -- Date of modification lower than date of creation**

![Application sample](http://1click.lv/github/pdfauthorverifier/pdfauditresult.png)


В проекте использованы следующие решения/наработки:

+ решение проблемы с вызовом ф-ции OnPropertyChanged при изменение значения для записи в ObservableCollection<T>

+ изменение значения в ObservableCollection<T> из много поточного приложения

+ 100% MVVM

+ только 100% Commands, никаких "Event-ов OnClick"

+ свой DataGrid и базовые стили к нему

+ триггеры стилей в DataGrid

+ многопоточный поиск файлов и многопоточный анализ файлов

