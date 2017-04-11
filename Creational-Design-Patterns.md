### **Creational Design Patterns**
 Creational Design Patterns generally deals with the way the objects are created or instantiated,It is decided at the time of class instantiation. It provides a more flexible approach of programming. Generally a class will not have a complete picture at the start of SDLC or it might not have requirements clearly defined and might be it unaware of what sub classes might be required later that is when Creational Design Patterns comes into Picture.
 First let us discuss about Factory Design Pattern.
 ### Factory Design Pattern
 A Factory Pattern or Factory method states that do not instantiate the object directly; Instead use the Abstract class or interface in order to instantiate the object i.e. It states let the subclass take the responsibility of instantiating an object via Abstract class or Interface.
 ### Advantages of Factory Design Pattern.
 1. It helps in loose coupling; If we use an instantiation via Interfaces or Abstract classes any subclass which implements this interface or extends an Abstract class can use the object. Thus, Testing also does not include application specific guidelines. It can be tested independently.

2. It lets subclass which object it needs in order to complete or implement the functionality.

The real world example of Factory Design Pattern is as follows.
   
Step 1: create an abstract class


      import java.io.*;      
      abstract class Plan{  
         protected double rate;  
         abstract void getRate();  
   
         public void calculateBill(int units){  
              System.out.println(units*rate);  
          }  
     }//end of Plan class.  


Step 2: Create a Concrete class which extends this subclass


     public class DomesticPlan extends Plan{
        //@Override
        public void getRate(){
          rate = 3.50
        }
     }// end of DomesticPlan class



    public class CommercialPlan extends Plan{
      //@Override
      public void getRate(){
        rate = 7.50;
      }
    }// End of Commercial class

   
   public class HolidayPlan extends Plan{
      @Override
      public void getRate(){
      rate = 5.50;
      }
    }// End Of Holiday plan class
 
Step 3: Create a plan factory class to get desired object of concrete class
      
    class GetPlanFactory{
     
      public Plan getPlan(String Plantype){
            
         if(planType == null) return null;
         if(planType.equalsIgnoreCase("DOMESTICPLAN")){
            return new DomesticPlan();
         }else if(planType.equalsIgnoreCase("COMMERCIALPLAN")){
            return new CommercialPlan();
         }else if(planType.equalsIgnoreCase("HOLIDAYPLAN")){
            return new HolidayPlan();
         }
         return null;
      }
    }// end of GetPlan Factory

Step 4: Generate bill by using GetPlanFactory Just by passing the type of concrete class name required via a String.
         



          public class GenerateBill{
           
               GetPlanFactory planFactory = new GetPlanFactory();  
              System.out.print("Enter the name of plan for which the bill will be generated: ");  
              BufferedReader br=new BufferedReader(new InputStreamReader(System.in));  
  
              String planName=br.readLine();  
              System.out.print("Enter the number of units for bill will be calculated: ");  
              int units=Integer.parseInt(br.readLine());  
  
              Plan p = planFactory.getPlan(planName);  
             //call getRate() method and calculateBill()method of DomesticPaln.  
  
          System.out.print("Bill amount for "+planName+" of  "+units+" units is: ");  
           p.getRate();  
           p.calculateBill(units);  
        }  

         }