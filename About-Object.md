##对象基本方法
1.equals(Object o) - 这会让你知道是否两个对象可认为是“相等”的
2.getClass() - 告诉你此对象是由那个类初始化的
3.hashCode() - 列出此对象的哈希代码，你可以把它想成是一个唯一的ID
4.toString() - 列出类的名称和一个我们不太关心的数字

##继承要点
1、子类通过关键字extends继承父类。
2、子类会继承父类所有public或protected类型的实例变量和方法，但不会继承父类所有private类型的变量和方法（这类变量和方法对子类不可见）。
3、继承下来的方法可以被覆盖掉，但实例变量不能被覆盖掉。
##多态
“多态”意味着“很多形式”

如果引用是个遥控器，则当你在继承树往下走时，会发现遥控器的按钮越来越多。Object的遥控器只有几个按钮而已，但Dog的遥控器就会包含来自Object和自己定义的按钮。越接近具体的类会有越多的按钮。

当然这也不是绝对的，子类也有可能不会加入任何新的方法，而只是覆盖过一些方法罢了，重点在于如果对象的类型是Dog，而引用它的却是Object，则它不能调用Dog的方法。

转换回原来的类型

将Object类型转换成Dog，如此才能用Dog的方法操作。

object o = al.get(index);
Dog d = (Dog) o; //将类型转换成Dog
d.roam();
如果不能确定它是Dog，你可以使用instanceof这个运算符来检查。若是类型转换错了，你会在执行期遇到ClassCastException异常并且终止。

if (o instanceof Dog) {
    Dog d = (Dog) o;
}

>原因解答：Object o = myArrayList.get(0)作用是取出myArrayList数组里面的0号元素也就是第一个对象,并且将它起名为o，此时o的类是Object（或者说虚拟机默认他是Object），但是实际上他是Dog。为了能使用它需要把类转换回来。

课后练习： ​> 声明一个Object对象，然后强制转换成Dog类型并判断是否转换成功。Dog.java
<pre><code>
import java.util.*;

public class Dog {
    public void eat() {
        System.out.println("狗狗吃骨头");
    }
    
    public static void main(String[] args) {
        ArrayList<Object> myArrayList = new ArrayList<Object>();
        Dog aDog = new Dog();
        myArrayList.add(aDog);
        
        //在这里写代码，p的eat()可执行，o的eat()不可执行
        /*
        Object o=myArrayList.get(0);
        //对比o和aDog
        System.out.println("o是否是Dog类 " + (o instanceof Dog));//其实是true
        System.out.println("aDog是否是Object类 " + (aDog instanceof Object));
        System.out.println("o是否等于aDog对象: "+ aDog.equals(o));//true

        //change
        System.out.println("*********令o变成Dog对象************");
        Dog p=(Dog) o;
        System.out.println("p是否是Dog类: " + (p instanceof Dog));//true
        System.out.println("p是否等于aDog对象: "+ aDog.equals(o));//
        p.eat();//可执行
        Dog p2=(Dog) o;
        p2.eat();、、可执行
        */
        
        //答案写法，两个eat()都可执行
        Object o = myArrayList.get(0);
		Dog d1 = (Dog) o; //将类型转换成Dog
		d1.eat();
		if (o instanceof Dog) {
   			Dog d2 = (Dog) o;
   			d2.eat();
		}
        
    }
}</code></pre>

#易错之处
###ArrayList<Object>
ArrayList<Object>定义一个Object类数组，而非Object对象，它这个容器里面的对象都是Object类型，而非Dog类型，因此不应该隶属于Dog类。若为ArrayList<Dog>则创建的皆为Dog类的对象，它定义的便是一个装着Dog Class的容器（数组）。

在ArrayList<Object>创建的数组中（例如myList），使用myList.get(0)可以取出第0个对象
<pre><code>
import java.util.*;
public class Dog {
    public void eat() {
        System.out.println("狗狗吃骨头");
    }
    
    public static void main(String[] args) {
        **ArrayList<Object> myArrayList = new ArrayList<Object>();**
        Dog aDog = new Dog();
        myArrayList.add(aDog);
        //在这里写代码
        **System.out.println(myArrayList instanceof Dog);**
        
        System.out.println(al.get(index));
        
    }
}
</code></pre>
###Instanceof
'对象 instanceof 对象' 返回一个boolean值，但以为对象名称与intanceof空格相连，若与字符串一起输出，编译器不认得，因此要加括号

`System.out.println("o是否是Dog类 " + (o instanceof Dog));`