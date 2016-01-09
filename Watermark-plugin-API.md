### API плагина watermark.js
####Формат вызова метода плагина:

    $("selector").watermark("method_name", params);

* "selector" -  селектор блока с водяным знаком  
* "method_name" - имя метода плагина  
* params - параметры метода  

Плагин поддерживает работу цепочкой методов (method chain), каждый метод модифицирует переданный ему блок (из $("selector"))
и возвращает его. Чтобы к одному блоку применить сразу несколько модификаций, можно писать так:

    $("selector").watermark("method1", params1)  
                 .watermark("method2", params2)  
                 .watermark("method3", params3);  

####Список публичных методов плагина

#####Методы перемещения
* move_up: function(offset)  
* move_down: function(offset)  
* move_left: function(offset)  
* move_right :function(offset)  

Эти методы двигают блок в соответствующем направлении на значение offset относительно его текущей позиции. Например:

    $("#block").watermark("move_up", 50);

передвинет элемент #block на 50 пикселей вверх относительно текущей позиции.

#####Позиционирование
* position_at: function(valueHor, valueVert)    

Помещает блок в указанной позиции относительно родительского блока. Принимаемые значения параметров:  

_valueHor:_  
* left  
* center  
* right


_valueVert:_  
* top  
* center  
* bottom

Следующий код установит блок в нижнем правом углу родительского элемента:

    $("#block").watermark("position_at", "right", "bottom");

* coordinate_x: function(x)    
* coordinate_y: function(y)    

Помещает блок в указанных абсолютных координатах относительно родительского блока. 

Следующий код установит блоку left=50 и top=70:

    $("#block").watermark("coordinate_x", 50)  
               .watermark("coordinate_y", 70);  

#####Прочие методы
* image: function(imgPath) - устанавливает изображение водяного знака  
* opacity: function(value) - устанавливает прозрачность  
* size_width: function(width) - меняет ширину
* size_height: function - меняет высоту

Методы изменения размера сохраняют позицию, если перед этим был вызван метод _position_at_