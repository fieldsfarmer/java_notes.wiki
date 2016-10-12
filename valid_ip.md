```java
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