import java.util.Random;
import java.util.Scanner;

public class Multiply1 {
  public static int score;
  public static int correctanswer;
  public static int incorrectanswer;
  public static int noofQuestions;
   // Scanner input = new Scanner(System.in);
   // Scanner sc = new Scanner(System.in);
	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int studentlevel;
		//int correctanswer=0;
		@SuppressWarnings("resource")
		Scanner input = new Scanner(System.in);
		Scanner sc = new Scanner(System.in); 
		//Take input during runtime
		String response="1";
		
		do{
	   
		System.out.println("Enter your Difficulty Level");
		System.out.println("1 for Easy Level");
		System.out.println("2 for Medium Level");
		System.out.println("3 for Difficult level");
		studentlevel=input.nextInt();  //Enter 1,2,3 for level
		if (studentlevel == 1) {
			Random randomNumbers = new Random();
			int answer; // the correct answer.
			// get two random numbers between 1 and 4.
			
			//Random rn = new Random();
                        //int range = maximum - minimum + 1;
                        //int randomNum =  rn.nextInt(range) + minimum;
           
			int digit1 = randomNumbers.nextInt(4)+1;
			int digit2 = randomNumbers.nextInt(4)+1;
			answer = digit1 * digit2;
			System.out.printf("How much is %d times %d?\n", digit1, digit2);
			int studentGuess; // the user's guess.
			int count=0;
			do {                
			   System.out.println("Enter your answer (-1 to exit):");
			   studentGuess = input.nextInt();
			   //count=0;
			   if(count==0 && studentGuess==answer)
			      {score=score+2;
			      correctanswer++;
			      
				  System.out.println(Multiply1.correctanswer);
				  break;}
					
			   else if(count==1 && studentGuess==answer)
			      {score++;
			      correctanswer++;
				  break;}
			   else if(count>1 && studentGuess==answer)
			       {incorrectanswer++;
                      //System.out.println("correct is %d",answer);
			         //Represents No of Questions Attempted
			     
			           break;}
						count++;
						
						System.out.println(correctanswer);
			    } while (count< 2);
				 
				 
	} else if (studentlevel == 2) {
			Random randomNumbers = new Random();
			int answer; // the correct answer.
			// get two random numbers between 5 and 8.
			int digit1 = randomNumbers.nextInt(4)+5;
			int digit2 = randomNumbers.nextInt(4)+5;
			answer = digit1 * digit2;
			System.out.printf("How much is %d times %d?\n", digit1, digit2);
			int studentGuess; // the user's guess.
			int count=0;
			do {                
			   System.out.println("Enter your answer (-1 to exit):");
			   studentGuess = input.nextInt();
			   count=0;
			   if(count==0 && studentGuess==answer)
			      {score=score+2;
			      correctanswer++;
			      System.out.println(Multiply1.correctanswer);
                   break;}
			   else if(count==1 && studentGuess==answer)
			      {score++;
			      correctanswer++;
				  break;}
			   else if(count>1 && studentGuess==answer)
			       {incorrectanswer++;
                     //System.out.println("correct is %d",answer);
			        count++;//Represents No of Questions Attempted
			     
			         break;}
			    }while(count<2);
		}
		else if (studentlevel == 3) {
			Random randomNumbers = new Random();
			int answer; // the correct answer.
			// get two random numbers between 1 and 4.
			int digit1 = randomNumbers.nextInt(3)+9;
			int digit2 = randomNumbers.nextInt(3)+9;
			answer = digit1 * digit2;
			System.out.printf("How much is %d times %d?\n", digit1, digit2);
			int studentGuess; // the user's guess.
			int count=0;
			do {                
			   System.out.println("Enter your answer (-1 to exit):");
			   studentGuess = input.nextInt();
			   count=0;
			   if(count==0 && studentGuess==answer)
			      {score=score+2;
			      correctanswer++;
			      System.out.println(Multiply1.correctanswer);
                    break;}
			   if(count==1 && studentGuess==answer)
			      {score++;
			      correctanswer++;
				  break;}
			   if(count>1 && studentGuess==answer)
			       {incorrectanswer++;
                     count++;//Represents No of Questions Attempted
					// System.out.println("correct is %d",answer);
					break;}
		    }while(count<2);
		}
		System.out.println(" Say y for Yes or N for No: \n");
		  
		
		 noofQuestions=+1;
		}while(sc.hasNext() && (sc.nextLine().equalsIgnoreCase("y")));
		//System.out.println(correctanswer);
		//call for Reprt as desired
		
		System.out.println(Multiply1.correctanswer);//No of Correct Answer
		System.out.println(Multiply1.incorrectanswer);//No of Incorrect Answer
		System.out.println(Multiply1.noofQuestions);//No of Questions being Asked
		}
	
}