```java
/*
An IP address is a String in the form "A.B.C.D", where the
values of A, B, C, D range from 0 to 255. Leading zeros are
allowed, but the length cannot be larger then 3.
Valid:
000.12.12.034
121.234.21.12
23.45.12.56

Invalid:
000.12.34.56.78
666.666.12.34
.12.34.56.78
12.23.34.56.
I.am.not.
*/

public class MyRegex extends Solution{
	public static String pattern;
	public MyRegex(String IP){
		pattern = IP;
	}
	public boolean isValid(){
		return false;
	}
}

class Solution{
	public static void main(String[] args) {
		Scanner in = new Scanner(System.in);
		while(in.hasNext()){
			String ip = in.next();
			MyRegex mr = new MyRegex(ip);
			System.out.println(mr.isValid());
		}
	}
}
```