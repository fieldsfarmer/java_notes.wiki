```java
class Food {
  public void serveFood() {
    System.out.println("I'm serving " + getClass().getName());
  }
}
class Meat extends Food {
}
class Fruit extends Food {
}

public class FoodFactory{

  public Food getFood(String food) {
    if ("Meat".equals(food)) {
      return new Meat();
    } else if ("Fruit".equals(food)) {
      return new Fruit();
    }
    throw new IllegalArgumentException("No food found with name " + food);
  }
  public static void main(String[] args) {
    FoodFactory ff = new FoodFactory();
  	Food f1 = ff.getFood("Fruit");
    Food f2 = ff.getFood("Meat");
    f1.serveFood(); 
    f2.serveFood();
    System.out.println(f1.getClass().getSuperclass().getName());
    System.out.println(f1.getClass().getName());
    System.out.println(f2.getClass().getName());
  }
}


// Input:
FoodFactory ff = new FoodFactory();
Food f1 = ff.getFood('Fruit');
Food f2 = ff.getFood('Meat');
f1.serveFood(); 
f2.serveFood();
System.out.println(f1.getClass().getSuperclass().getName());
System.out.println(f1.getClass().getName());
System.out.println(f2.getClass().getName());

//Output:
// I'm serving Fruit
// I'm serving Meat
// Food
// Fruit
// Meat
```