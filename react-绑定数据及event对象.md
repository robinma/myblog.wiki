### 今天一同事发来一张图片

![react-code](https://github.com/robinma/myblog/blob/master/blog/imgs/react-100716.jpg)

***问我对上面代码onclick有没有什么好的写法。
 

功能主要实现向调用方法传递event对象和数据。

平时写react事件传递方法时，主要写法如下：
    
    <a href="javascript:;"
        className="link link-add"
        onClick={self.addNewFiled.bind(self, data)}>
        {modifyClounm.id? '更新' : '添加'}
    </a>

但是不可以直接获取event对象。如果使用

    <a href="javascript:;"
        className="link link-add"
        onClick={self.addNewFiled}>
        {modifyClounm.id? '更新' : '添加'}
    </a>

则addNewFiled的this指向则不是我想要的

经过查找，最后找到了一种方式[引用](http://stackoverflow.com/questions/27397266/onclick-event-binding-in-react-js)

    onClick={(event) => self.testEvn.bind(self, event, '123')()}

这样就可以把event和数据传到前端了

----

后来交流量，发现一个更好的方法，就是在使用如下代码时

    onClick={self.addNewFiled.bind(self, data)}>

方法：

    addNewFiled(data, event)

方法最后一个参数，就是event对象，猜测应该是react对bind方法进行了处理，自动加上了event对象。

