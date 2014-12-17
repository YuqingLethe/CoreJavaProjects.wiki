##substring
###str.substring(start, end)
Chars beginning at start
Up to but not including end

###str＝str.substring(int beginIndex);
截取掉str从首字母起长度为beginIndex的字符串，将剩余字符串赋值给str；注意str的长度，若为0，求倒数几位要小心 e.g.不可用str.length()-1 之类的求最后一位

###str＝str.substring(int beginIndex，int endIndex);
截取str中从beginIndex开始至endIndex结束时的字符串，并将其赋值给str;

##ParseInt()      
Syntax:
All the variant of this method are given below:  没法转letter，只能转数字

>static int parseInt(String s)

>static int parseInt(String s, int radix)

s -- This is a string representation of decimal.
radix -- This would be used to convert String s into integer.
###parseInt(String s): 
This returns an integer (decimal only) (decimal 十进制，也表示小数).
###parseInt(int i): 
This returns an integer, given a string representation of decimal, binary, octal, or hexadecimal (radix equals 10, 2, 8, or 16 respectively) numbers as input.

<pre><code>
Example:
public class Test{ 
public static void main(String args[]){
int x =Integer.parseInt("9");
double c = Double.parseDouble("5");
int b = Integer.parseInt("444",16);

System.out.println(x);
System.out.println(c);
System.out.println(b);
}
}
This produces the following result:
9
5.0
1092
</code></pre>

##String.equals() vs String.equalsIgnoreCase()
String.equals()对大小写敏感，而String.equalsIgnoreCase()忽略大小写