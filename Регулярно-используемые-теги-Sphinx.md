# Дополнительные соглашения

Подстановки как на docs.qgis.org не используются

# Теги

* Название программы - ``:program:`NextGIS QGIS` :program:`NextGIS Web`  ``
* Команда или кнопка - ```:guilabel:`Сгруппировать выделенное` :guilabel:`Создать`   ```.  Any label used in the interface should be marked with this role, including button labels, window titles, field names, menu and menu selection names, and even values in selection lists.
* Пункт меню - `` :menuselection:`Модули --> Название --> Название`. ``
* Иллюстрация с подписью - `
```
.. figure:: _static/LREGQGISSelect.png
   :name: LREGQGISSelect
   :align: center
   :width: 15cm
   
   Выделение нескольких объектов. В таблице атрибутов - режим "Выделенные объекты".
```

* Список. Перед списком нужна пустая строка.
```

* Лесоустроительная информация
* Снимки с космического аппарата Pleiades.
```
* Примечание
```
.. note::

   Это поведение может быть переопределено в панели ‘Layer order’.
```

* Совет
```
.. tip::
   
   Наиболее удобно воспользоваться программой ...
```

* Предупреждение
```
.. warning::

   Формат файла должен быть GeoTIFF.
```

* Длинное тире
```
---
```

* Гиперссылки
```
#первый файл
Инструкция по установке находится в разделе ":ref:`ngw_install_qgis`".

#другой файл
.. _`label_toolbars`:

Панель инструментов
-------------------------------
```

Ссылка на рисунок:
```
См. :numref:`LREGQGISSelect`
```

* Разделы
```
=, for sections
-, for subsections
^, for subsubsections
", for paragraphs
```