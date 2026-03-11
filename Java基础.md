### **Java基础**

**如何创建一个Java程序：**

```java
public class Main{//新建一个类，注意类的名字与文件名字相同，每个文件中只能有一个public类，但可以有多个非public类，但是每个public类的名字必须和文件名保持一致。
    public static void main(String[] args)//类中的主方法
    {
        static：表示该方法属于类本身，不需要创建对象即可调用。
    }
}
```

**如何输入**

```java
import java.util.Scanner;//先Scanner类
Scanner sc = new Scanner(System.in);//创建Scanner对象,使用这个对象调用方法，并将其绑定到标准输入（System.in）；
int age = sc.nextInt();
```

**如何输出**

```c++
System.out.println("")//加ln是换行
//如果要输出一行的字符和其他的混合
import java.util.Scanner;
public class out {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int a=sc.nextInt();
        System.out.println("nh"+a+"hh");//就可以像这样用+连接
    }
}

```

**另外**

循环，选择，等都与c语言一样。

### 数组

```java
int []arr//定义一个数组
int arr[]//另一种格式
int []arr=new int[]{11,22,33};//初始化数组
int [] arr={11,22,33};
int [] arr=new int [5];
```

数组创建完毕后长度就不能改变了。

附值和遍历和c都一样

Java数组和c语言还有一点不相同

```JAVA
import java.util.Scanner;
public class out {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n=sc.nextInt();
        int []arr=new int[n];//可以动态开辟数组
        for(int i=0;i<n;i++)
            arr[i]=sc.nextInt();
        for(int i=0;i<n;i++)
            System.out.print(arr[i]+" ");
    }
}

```

不同于c语言

还要用malloc开辟。

### switch语句



```java
String result = switch (day) {
case 1 -> "周一";
case 2 -> "周二";
case 3 -> "周三";
default -> {
    // 复杂逻辑可用代码块
    String output = "无效日期";
    yield output; // 返回值
}
        };
System.out.println(result);// 输出：周三
```
### **Java字符串**

是定义在Java.lang包中的，是核心包，不需要导包。

字符串不能改变，一旦被定义就不能发生改变。

作为引用数据类型

string类的数据是放在堆区的

它会返回一个地址给给方法体。

```java
String s1="123"//最简单的构造字符串的方法
String s1=new String();//创建字符串对象（空字符串）
String s1=String（"abc"）//很费事
char [] ch={'a','b','c','d'};
String s4=new String(ch);//把字符数组改造成字符串
因为字符串的值是不能发生改变的，所以可以把字符串先变成字符数组，然后改变内容，再变成字符串。
byte [] by={97,98,99,100}
String s4=new String(by);//把字节数组变成字符串，其中字节全部变成字符//abcd
d= Integer.parseInt(s)；//如果字符串是纯数字，可以转化为整型
```

`==`的比较对于普通的数据类型是比较内容，而引用数据类型是比较地址值。

**比较**

boolean equals(完全一样才是true)

boolean equalsIgnoreCase(要比较的字符串)忽略大小写的比较

**截取**

`String substring(int beginindex,int endlndex)`

**注意点**：包头不包尾，包左不包右

**替换**

```java
talk.replace("TMD","***");//将字符"TMD"替换为"***";
```



#### `StringBuilder`的常见用法

`StringBuilder`与`String`的区别：

前者的数据可以变化，后者只要开始被定义好就不会再变化。

所以对于要变化的字符串，需要用前者。

```java
StringBuilder append(任意类型)//添加数据，返回对象本身
StringBuilder sb;
sb.reverse();//反转容器里的内容
sb.length();//获取字符串的长度
sb.toString();//转化为字符串
```

#### **`stringjoiner`**

```java
StringJoiner sj=new stringjoiner("---")//指定拼接的间隔符合
StringJoiner sj=new StringJoiner(",","[","]");//指定拼接的间隔符号，开始符号，结束符号。
```

#### 集合`ArrayList`

在Java.lang包内

需要导包

`import java.util.ArrayList`

集合长度可变主要存引用数据类型

基本数据类型——>包装类

包装类

![b7557294c9a7c47681cded030db0f5e2](D:/jilu/Tencent Files/1500463997/nt_qq/nt_data/Pic/2025-05/Ori/b7557294c9a7c47681cded030db0f5e2.jpg)

定义：

```java
import java.util.ArrayList;
ArrayList<String> list=new ArrayList<>();//String的集合
ArrayList<Character> ch=new ArrayList<>();//char的集合
ArrayList<String> list = new ArrayList<>();
        list.add("A");
        list.add("B");
        list.add(1, "C");  // ["A", "C", "B"]

        System.out.println(list.get(0));  // A；获得0索引的集合元素
        list.set(2, "D");   // ["A", "C", "D"]：替换

        list.remove("C");   // ["A", "D"]：移除，把"C"从集合移除
        list.remove(0);     // ["D"]

        // 遍历
        for(int i=0;i<list.size();i++)
        {
            System.out.println(list.get(i));
        }

```

### java 存储内存图

![image-20250705095901637](../../../AppData/Roaming/Typora/typora-user-images/image-20250705095901637.png)

串池在堆内存中

![image-20250705100112547](../../../AppData/Roaming/Typora/typora-user-images/image-20250705100112547.png)

当直接附值的时候，系统会在串池中观察是否有该字符串，如果有就直接附值，如果没有就创建一个再传地址

new出来的字符串都是再堆里开辟一个新的字符串

`next()`是new出来的，是开辟了一个新的地址

### 面向对象

类分为JavaBean类，测试类，工具类。

**工具类：**1.类名见名知意2.私有化构造方法（构造函数）

就是构造了一个类里面全是方法，这就是工具类

**JavaBean类**：就是含有成员变量以及成员方法的类

**测试类**：就是含有psvm的类，可以调用JavaBean类以及工具类。

1. **一个文件一个 `public` 类**：
	Java 文件中只能有一个 `public class`，且文件名必须与 `public` 类名一致。例如，`Person.java` 文件中只能有一个 `public class Person`。
2. **成员变量初始化**：
	- 如果不初始化，成员变量会赋予默认值（如 `int` 默认是 `0`，对象默认是 `null`）。
	- 局部变量（方法内的变量）必须手动初始化。
3. **构造方法规则**：
	- 如果没有显式定义构造方法，编译器会生成一个**无参默认构造方法**。
	- 如果定义了有参构造方法，编译器不会生成默认构造方法，需要手动添加。
4. **访问修饰符**：
	- `private`: 仅本类内可见。
	- `protected`: 本类、同包类、子类可见。
	- `public`: 所有类可见。

**如何创建类：**

```java 
public class 类名{//public：对象的类型，class：用来声明类
    private 成员变量
    public 成员方法
}
```

```java
// 类修饰符：public
public class Person {
    // 成员变量（属性）
    private String name;  // 私有变量
    private int age;
    // 构造方法（初始化对象）
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
    // 成员方法（行为）
    public void sayHello() {
        System.out.println("Hello, my name is " + name);
    }
    // Getter 和 Setter（访问私有变量）
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
}
```

在类外无法访问类中的**私有**成员变量，但是在类内的方法可以。

**构造函数的重载：**可以定义一个参数的，以及多个参数的。

### 对象数组

既然每个数据类型都有自己的数组

呢么对象也有自己的数组

一定记住数组声明时，不能在前面的[]声明大小。

```java
class Person {
    String name;
    int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

public class Main {
    public static void main(String[] args) {
        // 方式1: 两步初始化
        Person[] arr1 = new Person[2];
        arr1[0] = new Person("Alice", 25);
        arr1[1] = new Person("Bob", 30);

        // 方式2: 声明时直接初始化
        Person[] arr2 = new Person[] {
            new Person("Charlie", 28),
            new Person("David", 32)
        };

        // 方式3: 简化初始化
        Person[] arr3 = {
            new Person("Eve", 24),
            new Person("Frank", 40)
        };

    }
}
```



### 静态变量

c++附值是

```c++
class A{static int a;};
int A::a=10;//类外定义值
```

在Java中

```java
public class student{
    Static int a;
}
student.a=10;//可以类附值，也可以对象附值。
```

静态对象是优先于对象而存在的

### 继承

继承的语句:如果是A继承B

`public class A extend B{}`

java继承的特点：Java是单继承不是多继承，Java可以多级继承，Java所有的类都继承于Object类

被**public **修饰的类：类名和文件名需要保持一致

Java中的构造方法不能被继承

Java的成员变量能被继承但是，`private`修饰的变量不能被访问

Java的成员方法只有public可以被继承

**具体实现方法**：建立了一个虚方法表里面放非private非static非final的变量，继承的时候把虚方法表向下传递，每个继承的类再加入自己的虚方法

#### 成员变量的访问特点

就近原则

this super

#### 方法重写

![image-20250711140754203](../../../AppData/Roaming/Typora/typora-user-images/image-20250711140754203.png)

```java
public class text {
    public static void main(String[] args) {
        C c = new C();
        c.a();//输出b
        //说明b重写虚方法表之后，a的方法不见了
    }
}
class A
{
    void a(){
        System.out.println('a');
}
}
class B extends A{

    @Override //要加注解
    void a(){
        System.out.println('b');
    }
}
class C extends B{
}

```

隐私性`public<protect<不写<private`

当private修饰时，构造函数可以往里面传数据，但是没法访问

#### 多态

![image-20250712171822624](../../../AppData/Roaming/Typora/typora-user-images/image-20250712171822624.png)

当设计一个函数往里面传递实参时

形参可以是父类

而实参可以是子类

调用的方法都是子类里面重写的方法

成员变量：编译看左边，运行看左边。

成员方法：编译看左边，运行看右边。

![image-20250712183123166](../../../AppData/Roaming/Typora/typora-user-images/image-20250712183123166.png)
 #### 包的特点

![image-20250712185224603](../../../AppData/Roaming/Typora/typora-user-images/image-20250712185224603.png)

### final关键字

![image-20250712185349241](../../../AppData/Roaming/Typora/typora-user-images/image-20250712185349241.png)

final修饰普通数据类型，它的值不能发生改变

final修饰引用数据类型，它的地址值不能发生改变

![image-20250712190453278](../../../AppData/Roaming/Typora/typora-user-images/image-20250712190453278.png)

#### 权限修饰符

![image-20250712190615883](../../../AppData/Roaming/Typora/typora-user-images/image-20250712190615883.png)

### 构造代码块

![image-20250712192331916](../../../AppData/Roaming/Typora/typora-user-images/image-20250712192331916.png)

### 静态代码块

![image-20250712192859590](../../../AppData/Roaming/Typora/typora-user-images/image-20250712192859590.png)

### 抽象

![image-20250712204743266](../../../AppData/Roaming/Typora/typora-user-images/image-20250712204743266.png)

### 接口

![image-20250712204908603](../../../AppData/Roaming/Typora/typora-user-images/image-20250712204908603.png)

**接口的成员**

![image-20250712214210938](../../../AppData/Roaming/Typora/typora-user-images/image-20250712214210938.png)

**接口和类的关系**

![image-20250712214303061](../../../AppData/Roaming/Typora/typora-user-images/image-20250712214303061.png)

![image-20250712214844947](../../../AppData/Roaming/Typora/typora-user-images/image-20250712214844947.png)

![image-20250712215629123](../../../AppData/Roaming/Typora/typora-user-images/image-20250712215629123.png)

### 适配器思想

**解决问题：**当我的类不需要实现接口的全部方法，我在中间建立一个适配器

![image-20250712220404496](../../../AppData/Roaming/Typora/typora-user-images/image-20250712220404496.png)

### 内部类

就是类中还有另外一个类

![image-20250712220810641](../../../AppData/Roaming/Typora/typora-user-images/image-20250712220810641.png)

![image-20250712222307176](../../../AppData/Roaming/Typora/typora-user-images/image-20250712222307176.png)

内部类：成员内部类，局部内部类，静态内部类，匿名内部类。

**成员内部类**：就像是类中的一个成员一样，不过这个成员里面有成员变量和成员方法。

内部类可以访问外部类中的全部变量，包括私有的，但是外部类不能访问内部类的变量，只能创建对象，然后用对象来调用

#### 匿名内部类

```java
new 类名或者接口名（）{
    重写方法；
}
```

相当于创建了一个类，然后创建了一个对象。

适用只用一次的类，并且把类传入方法中。

```java
public abstract swim{
    public abstract void Swim();
}//定义的抽象类
public void swim(swim s)
{
    s.Swim;
}//定义的方法
swim(
    new swim(){//定义匿名内部类
    @Ovrride//重写抽象类中的方法；
  public void Swim()
  {sout("游泳方法被执行了")；}
};
)
```

![image-20250820182140533](../../../AppData/Roaming/Typora/typora-user-images/image-20250820182140533.png)

#### 学到现在我的感悟

学了必须敲一遍，要不过一段时间就忘了，例外就是画一个思维图可以解决这些问题。

接口的一些拓展还不会

另外就是匿名类还不太会。

还有api感觉都要看一下

### JavaSwing

`JFrame`最外层的窗口

`JMenuBar`最上层的菜单

`JLabel`管理文字和图片的容器

#### JFrame

```java
public class tanchuanJFrame extends javax.swing.JFrame {//写一个类继承JFrame类，可以用名字来区分每个类的作用。
public tanchuanJFrame() {
    this.setSize(500, 500);//设置窗口大小
    this.setTitle("病毒");//给窗口起名字
    this.setAlwaysOnTop(true);//设置窗口置顶
    this.setLocationRelativeTo(null);//设置窗口居中
    this.setDefaultCloseOperation(3);//设置关闭模式0是关不掉，1是默认即关掉后不会停止虚拟机的进程，2是关闭所有窗口后，虚拟机的进程才结束，3是关闭第一个窗口后虚拟机接着会停止。
    this.setLayout(null);//设置取消图片居中
    this.setVisible(true);//设置窗口可见，一般放到最后写。
}
}

```

**补充**

```java
setLocation(x,y);
setColor();//可以new Color()也可以直接shi'y
```



#### JMenuBar

下面还有分类

最大的是JMenuBar

每一个选项是JMenu

选项中的每一个条目是JMenuItem

```java
private void initJMenuBar() {
        JMenuBar menuBar = new JMenuBar();//创建一个JMenuBar
        JMenu functionmenu = new JMenu("功能");//创建JMenu
        JMenuItem aboutmenu = new JMenuItem("声音");//创建JMenuItem
        JMenuItem acb=new JMenuItem("画面");
        functionmenu.add(aboutmenu);//将JMenuItem添加到JMenu中
        functionmenu.add(acb);//将JMenuItem添加到JMenu中
        menuBar.add(functionmenu);//将JMenu添加到JMenuBar中
        this.setJMenuBar(menuBar);//将JMenuBar添加到 JFrame中
    }
```

#### JLabel

```java
private void initimage() {
    //创建ImageIcon对象
    ImageIcon ii = new ImageIcon("C:\\Users\\WFZ\\Pictures\\生成学生管理系统界面图.png");
    //创建一个JLabel对象（管理容器）
    JLabel label = new JLabel(ii);
    //设置图片位置
    label.setBounds(0, 0, 500, 500);
    //将JLabel对象添加进入主界面
    this.getContentPane().add(label);
}
```

### 事件

事件源：按钮，图片，窗体…

事件：某些操作，比如鼠标单击，滑动等。

绑定监听：当事件源上发生了某个事件，则执行某段代码。

**动作监听（actionListener）**：可以监听鼠标单击和空格，但是没有区分，只要其中一个执行（空格或者单击）了，都会执行命令。  

**鼠标监听（mouseListener）**：能够监听划入，划出，摁下不松，松开，以及单击；

**加载图片的细节**：先加载的在上方，后加载的在下方。

### 正则表达式

是一种用很少的内容就可以体现字符串规则的工具。

比如

```java
.//用于匹配单个字符
\d//用于匹配数字字符
    \D//匹配非数字字符
    \s//匹配空白字符\t\n等
    \S//匹配非空白字符
    \w//匹配字母（大小写）数字下划线
    [a-z&&[def]]	//交集：匹配 d, e, 或 f	即匹配在 a-z 范围内，并且也在 [def] 内的字符
    [a-z&&[^bc]]	//减法：匹配 a-z 但不包括 b 和 c	等价于 [ad-z]
  量词
    ？//0次或一次
    *//0次或多次
    +//一次或多次
{n}//恰好多次
{n,}//至少n次
{n，m}//至少n次但不超过m次
```

#### 和正则表达式相关的字符串方法

```java
replaceAll(regex,s);//按照正则表达式的规则进行替换
split(regex);//按照正则表达式的规则切割字符串
```

### 集合

单列集合和双列集合

单列集合：一次添加一个数据

双列集合：一次添加一对数据

![image-20251030173012119](../../../AppData/Roaming/Typora/typora-user-images/image-20251030173012119.png)

红色的是接口，蓝色的是可实现类

list：有序，可重复，有索引

collection的方法

![image-20260128113740302](../../../AppData/Roaming/Typora/typora-user-images/image-20260128113740302.png)

#### 迭代器

在迭代器工作时，不能通过集合的删除方法删除元素，可以通过迭代器的方法来删除

```java
iterator.remove();
```

对于foreach则没有这个方法，即增强for

可以通过一个集合记录所有要删除的值，然后使用集合的`removeAll(list)`方法来做

#### Set

set：无序，不重复，无索引

**`hashCode()` 方法只能由引用数据类型（对象）直接调用**，基本数据类型无法直接调用 `hashCode()`

**hashcode()**方法是来计算对象的哈希值，从而计算出对象实际存放的位置。

Set集合下面分为了Hashset,linkedHashset以及Treeset

当Hashset以及linkedHashset都是以哈希表为底层，如果想存放抽象数据类型时，需要重写hashcode()以及equals()方法（Hashset是数组以及链表以及红黑树，linkedHashset是再Hashset的基础上在元素上添加了双向链表）

Treeset底层使用的是红黑树，所以添加抽象数据类型只需要让这个类继承comparable接口，并且重写其中的抽象方法

### 双列集合

![image-20260126172432500](../../../AppData/Roaming/Typora/typora-user-images/image-20260126172432500.png)

它有对应的操作

![image-20260126172807957](../../../AppData/Roaming/Typora/typora-user-images/image-20260126172807957.png)

**`put方法的细节`**如果键不存在，那么直接把键值对对象添加到map集合中

如果键存在，那么直接把原有的对象覆盖，并且返回原有的对象值。

<img src="../../../AppData/Roaming/Typora/typora-user-images/image-20260126184343054.png" alt="image-20260126184343054" style="zoom:50%;" />





1.map是什么2.map的方法（增删改查）3.map的获取。获取键的集合，获取值的集合，获取键值对文件操作

**Map**：可以获得它键的集合 - >`map.keySet();`

​	    也可以获得它的键值对集合 - >`map.entrySet();`

​	当然也可以获取它的值的集合，不过和上面两个有差异，他获取的是Collection集合。为啥不是set集合呢，因为set要求不能重复，而值是可以重复的，所以不能用set。

​	并且更神奇的一点是，这个值的集合是map的映射，如果值集合发生了改变，那么map集合也会改变。

那么map集合可以发生上面改变呢。1.可以删除用`remove()`方法 —–>导致这个值相关的键值对丢失（remove会删掉第一个匹配的元素）。其他就不行了，尽管Collection有put方法，可是没有对应的键无法添加值。

**Entry**：这是一个键值对对象，包含了一个键与一个值。如果想获取键或者值的话非常简单- >getValue()或者是getKey（）；

### File

要想让程序对文件进行操作

一是要有文件的路径

二是要对文件进行读写

对于路径

**路径**：1.相对路径：不带盘符的2.不带盘符的

- File对象就表示一个路径，可以是文件的路径、也可以是文件夹的路径

- 这个路径可以是存在的，也允许是不存在的



![image-20250716175526650](../../../AppData/Roaming/Typora/typora-user-images/image-20250716175526650.png)

第二个`File file = new File("C:\\Users\\docs", "data.txt");
// 等同于创建 File("C:\\Users\\docs\\data.txt")`

第三个注意是File对象

#### File的常见成员方法(判断、获取)

![image-20250716185026578](../../../AppData/Roaming/Typora/typora-user-images/image-20250716185026578.png)

`f.length()`得到的是文件的大小，不是文件夹的大小

得到的长度为字节数量/1024

可以得到kb/1024得到mb

#### File的常见成员方法(创建、删除)

![image-20250716190607300](../../../AppData/Roaming/Typora/typora-user-images/image-20250716190607300.png)

#### 文件遍历

```java
File[] files = f4.listFiles();
for (File file : files) {
    System.out.println(file.getName());
}
```

### io流

实现了对文件的读写

包

```java
import java.io.FileOutputStream
```

写入操作

```java
FileOutputStream fos = new FileOutputStream(对应的路径，续写开关)//默认是关上的
fos.write(97);//向文件中输入字符
byte [] arr={99,100,101};
fos.write(arr);
fos.close();//关闭

```

输出操作

```java
   while( isr.read() != -1 ) {
            b = isr.read();
            System.out.print((char) b);
        }
为什么这个代码是错的，这个read指令是每次都只读取一个字符，、每使用一次指针就会向后指，使用不对
    while((b = isr.read())! = -1)
    {
        sout(b);
    }
```

```java
  public static void main(String[] args) throws IOException {
        FileInputStream inp = new FileInputStream("D:\\DOWN\\李常超（Lao乾妈）-盗墓笔记·十年人间.mp3");
        FileOutputStream onp = new FileOutputStream("D:\\备份\\daoban2.mp3");
        byte[] buf = new byte[1024*1024*10];
        int len;
        while((len=inp.read(buf))!=-1){
            System.out.println(Arrays.toString(buf));
            onp.write(buf,0,len);
        }
        inp.close();
        onp.close();

```

### Io流（新）

io流实现了对文件的读写，可以让数据序列化

其中io流分为字节流与字符流

**字节流**：`IputStream与OutputStream`

**字符流**：`Reader与Writer`

然后他们俩可以互相转换通过`InputStreamReader以及OutputStreamWriter`;

下面来介绍一下它们两个以及它们之间的区别

#### 字节流

可以操作所有类型的文件

```视图
						┌─────────────────────┐
                        │   InputStream        │ ← 抽象类，字节输入流的根
                        │  (抽象类)            │
                        └─────────┬───────────┘
                                  │
     ┌────────────────────────────┼────────────────────────────┐
     │             │             │             │              │
┌────▼─────┐  ┌───▼─────┐  ┌────▼──────┐  ┌───▼────┐  ┌─────▼──────┐
│FileInput-│  │ByteArray│  │PipedInput-│  │Filter- │  │ObjectInput-│
│Stream    │  │Input-   │  │Stream     │  │Input-  │  │Stream      │
│(文件输入)  │  │Stream   │  │(管道输入)  │  │Stream  │  │(对象反序列化)│
│          │  │(内存数组)│  │           │  │(过滤流) │  │            │
└──────────┘  └─────────┘  └───────────┘  └──┬─────┘  └────────────┘
                                              │
                           ┌──────────────────┴──────────────────┐
                           │                  │                   │
                    ┌──────▼──────┐    ┌─────▼──────┐    ┌──────▼──────┐
                    │BufferedInput│    │DataInput-  │    │Pushback-    │
                    │Stream       │    │Stream      │    │InputStream  │
                    │(缓冲输入流)  │     │(数据输入流) │     │(回退输入流)  │
                    └─────────────┘    └────────────┘    └─────────────┘
                    
                        ┌─────────────────────┐
                        │   OutputStream      │ ← 抽象类，字节输出流的根
                        │  (抽象类)            │
                        └─────────┬───────────┘
                                  │
     ┌────────────────────────────┼────────────────────────────┐
     │             │             │             │              │
┌────▼─────┐  ┌───▼──────┐ ┌────▼──────┐ ┌───▼────┐  ┌─────▼──────┐
│FileOutput│  │ByteArray │ │PipedOutput│ │Filter- │  │ObjectOutput│
│Stream    │  │Output-   │ │Stream     │ │Output- │  │Stream      │
│(文件输出)  │  │Stream   │ │(管道输出)  │ │Stream  │  │(对象序列化) │
│          │  │(内存数组) │ │           │ │(过滤流) │  │            │
└──────────┘  └──────────┘ └───────────┘ └──┬─────┘  └────────────┘
                                             │
                           ┌─────────────────┴─────────────────┐
                           │                  │                 │
                    ┌──────▼──────┐    ┌─────▼──────┐    ┌─────▼──────┐
                    │BufferedOut- │    │DataOutput- │    │PrintStream │
                    │putStream    │    │Stream      │    │(打印流)     │
                    │(缓冲输出流)   │    │(数据输出流) │    │System.out   │
                    └─────────────┘    └────────────┘    └────────────┘
```



#### 字符流

字符流只能操作纯文本文件

```视图
						┌─────────────────────┐
                        │      Reader         │ ← 抽象类，字符输入流的根
                        │  (抽象类)            │
                        └─────────┬───────────┘
                                  │
     ┌────────────────────────────┼────────────────────────────┐
     │             │             │             │              │
┌────▼────┐  ┌────▼──────┐  ┌───▼──────┐  ┌───▼────┐  ┌─────▼─────┐
│InputStream│ │CharArray │  │String-  │  │Piped- │  │Buffered-  │
│Reader     │ │Reader     │  │Reader    │  │Reader  │  │Reader     │
│(字节→字符) │ │(字符数组)  │  │(字符串)  │  │(管道)  │  │(缓冲读取)  │
│转换流     │ │          │  │          │  │       │  │           │
└────┬─────┘ └───────────┘  └──────────┘  └───────┘  └───────────┘
     │
┌────▼─────┐
│FileReader│ ← FileReader extends InputStreamReader
│(文件读取) │
└──────────┘

						┌─────────────────────┐
                        │      Writer         │ ← 抽象类，字符输出流的根
                        │  (抽象类)            │
                        └─────────┬───────────┘
                                  │
     ┌────────────────────────────┼────────────────────────────┐
     │             │             │             │              │
┌────▼─────┐  ┌───▼──────┐  ┌───▼──────┐  ┌───▼────┐  ┌─────▼──────┐
│OutputStream│ │CharArray │  │String-  │  │Piped- │  │Buffered-   │
│Writer      │ │Writer     │  │Writer   │  │Writer  │  │Writer      │
│(字符→字节)  │ │(字符数组)  │  │(字符串)  │  │(管道)  │  │(缓冲写入)  │
│转换流      │ │          │  │          │  │       │  │            │
└────┬──────┘ └───────────┘  └──────────┘  └───────┘  └────────────┘
     │
┌────▼─────┐
│FileWriter│ ← FileWriter extends OutputStreamWriter
│(文件写入) │
└──────────┘
```



### Stream流

使用Stream流分为**三步**

1.**获取Stream流**

2.使用中间方法

3.使用终结方法

#### 获取Stream流

1.单列集合使用的Collection里面的方法

```java
ArrayList<Stream> list = new ArrayList();
Stream<String> sm = list.stream();
```

2.双列集合获取Stream

```java
Map<String,String> mp = new HashMap();
mp.EntrySet().stream()
```

3. 数组获取Stream流

	```
	int [] arr = new int [] {1,2,3,4,5,6};
	Arrays.stream(arr).foreach(s->print(s));

4.离散的数字

```java
Stream.of(1,2,3,4,5,6).foreach();
```

Stream.of只能接收引用数据类型数组，不能接收基本数据类型数组

因为会把整个数组当成一个元素

#### 中间方法

![image-20260211180743716](../../../AppData/Roaming/Typora/typora-user-images/image-20260211180743716.png)

Stream流只能用一次，就是用过一次就不能在用了。

所以建议使用链式编程

#### 终结方法

![image-20260211184714173](../../../AppData/Roaming/Typora/typora-user-images/image-20260211184714173.png)

### 方法引用

**定义**：把已经有的方法拿过来用，当做函数式接口中抽象方法的方法体

![image-20260212124725058](../../../AppData/Roaming/Typora/typora-user-images/image-20260212124725058.png)

**方法引用：**分为三种情况

1.引用静态方法格式为类名：：方法名

2.引用成员方法 1.其他类=其他类的对象：：方法名

​				2.本类对象=this::方法名

​				3.父类对象=super：：方法名

3.引用构造方法 类名：：new

4.其他调用方式

类名引用方法：只能引用Stream中的数据所在类的方法，比如说Stream所在类是String类型的，那么这个方法就只能引用这个类中的方法。

并且要保证，抽象方法中的第二个参数及以后的参数，必须和方法的第一个参数及以后的参数一一对应

5.引用数组的构造方法

我看的视频大多数都是直接调用`toArray`方法然后传入 类型[] ::new

方法引用大多数都是为了节省代码，用一个已经存在的类传入到，一个需要方法接口的方法里面。

### 异常

![image-20260215153137186](../../../AppData/Roaming/Typora/typora-user-images/image-20260215153137186.png)

try-catch

1.如果捕获到异常则执行catch语句中的内容

2.如果没有就执行try。在这个体系以外的不受影响

**如果try中包含多个异常**

1.那么可以写多个catch来捕获

2.如果捕获到第一个异常那么下面的异常将不在执行

在JDK7以后，可以在catch里面用|来接收两种异常。前提是两种异常都有相同的处理方法

**如果没有捕获异常**

那么try-catch白写了

Throwable成员方法

![image-20260215161131440](../../../AppData/Roaming/Typora/typora-user-images/image-20260215161131440.png)

1.获取哪里发生了异常

2.获取异常的名字和信息

3.直接抛出详细的异常信息

![image-20260215175347540](../../../AppData/Roaming/Typora/typora-user-images/image-20260215175347540.png)

**自定义异常类**

格式：1.类名见名知意2.继承异常类

3.写构造方法`Alt + Insert`选中前两个构造方法

4.调用异常时，传入错误信息
