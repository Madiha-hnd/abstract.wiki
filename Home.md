# Abstract Class# 
<PRE>package learnjava.abc;


public abstract class Abstract {

        public int v=10;
        
public Abstract(int v){
    this.v=v;
}
public void salary(){
    System.out.print("hgdjsghd");
}
}
package learnjava.abc;

/**
 *
 * @author sila
 */
public class Clerk extends Abstract{
    public Clerk(int v){
        super(v);
        
    }
    @Override
    public void salary(){
        System.out.print("shajskj");
    }
    public static void main(String[] args){
        Abstract obj=new Abstract(3){};
        System.out.print(obj.v);
        obj.salary();
        
    }
}
# Interface# 
package learnjava.Interface;

/**
 *
 * @author sila
 */
public class A implements B{
@Override
public void C(){
System.out.println("print");
}
@Override
public void D(){
System.out.println("printed");
}
public int E(){
return 0;
}
public static void main(String[] args){
A obj=new A();
obj.C();
obj.D();
}
    
}
package learnjava.Interface;
public interface B {
    public void C();
    public void D();
    
}
</PRE>