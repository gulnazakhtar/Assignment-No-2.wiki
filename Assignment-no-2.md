/**
 *
 * @author Gulnaz
 */
public class Stack 
{
    public int [] stk = new int[10];
    public int top;
    public Stack()
    {
        this.top = -1;
    }
    public boolean isEmpty()
    {
       if(this.top == -1)
           return true;
       else 
           return false;
    }
    public boolean isFull()
    {
        if(this.top == (10-1))
            return true;
        else
            return false;
    }
    public void push(int number)
    {
        if(isFull() == true)
        {
            System.out.print(" The stack is full sorry cant add ");
        }
        else
        {
            this.top = this.top + 1;
            stk[this.top] = number;
        }
    }
    public int pop()
    {
        int num = 0;
        if(isEmpty() == true)
        {
            System.out.println(" Stack is empty no one element to pop");
        }
        else
        {
            num = stk[this.top];
            this.top = this.top -1;
        }
        return num;
    }
    public void display()
    {
        if(isEmpty() == true)
        {
           System.out.println(" Stack is empty no one element to display");  
        }
        else
        {
            System.out.println("Stack elements are: ");
            for(int i = this.top; i>=0; i --)
            {
                System.out.println(stk[i] + " ");
            }
        }
    }
     public static void main(String[] args)
     {
         Stack obj = new Stack();
         obj.push(67);
         obj.push(55);
         obj.push(23);
         obj.push(18);
         obj.push(49);
         obj.push(95);
         obj.display();
         obj.pop();
         obj.display();
     }
            }
