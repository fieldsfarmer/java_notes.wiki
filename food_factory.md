```java
class Food{

}

class FoodFactory extends Food{

}


// Input:
FoodFactory ff = new FoodFactory();
Food f1 = ff.getFood('Fruit');
Food f2 = ff.getFood('Meat');
f1.serveFood(); 
f2.serveFood();
System.out.println(f1.getClass().getSuperClass().getName());
System.out.println(f1.getClass().getName());
System.out.println(f2.getClass().getName());

//Output:
// I'm serving Fruit
// I'm serving Meat
// Food
// Fruit
// Meat
```