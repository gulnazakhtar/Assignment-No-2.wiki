package javaapplication19;
/**
 *
 * @author Gulnaz Akhter
 */

public class arraySort {
    
public int [] array;

public arraySort (int [] arr)
{
this.array = arr;
}
public void Sort(int [] array)
{
int temp;
for(int i = 0; i < array.length; i++)
{ 
    for(int j = i + 1; j < array.length; j++)
     if( array[j] < array[i])
      {
          temp = array[i];
          array[i] = array[j];
          array[j] = temp;
      }
}
}
public void display()
{ 
for(int i=0; i< arr.length; i++) 
    System.out.print(array[i] + "  ");
   System.out.println();
}
    public static void main(String[] args) 
    {
        int[] array={52,9,6,48,30}; 
        arraySort obj= new arraySort(array);
        System.out.println("array before sorted");
        obj.display();
         obj.Sort(array); 
         System.out.println("array in sorted form");
         obj.display();
        
        
        
    }
   } 
