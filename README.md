
import java.util.Scanner;

class StudentGreadCalculator{

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.println("Enter marks for English:");
        int sub1 = sc.nextInt();

        System.out.println("Enter marks for Hindi:");
        int sub2 = sc.nextInt();

        System.out.println("Enter marks for Marathi:");
        int sub3 = sc.nextInt();

        System.out.println("Enter marks for Physics:");
        int sub4 = sc.nextInt();

        System.out.println("Enter marks for Chemistry:");
        int sub5 = sc.nextInt();

        System.out.println("Enter marks for Mathematics:");
        int sub6 = sc.nextInt();

        int total = sub1 + sub2 + sub3 + sub4 + sub5 + sub6;
        Double Average = total / 6.0;

        String grade;

        if (Average >= 90) {
            grade = "A+";
        } else if(Average >= 80){
            grade = "A";
        }else if (Average >= 70) {
            grade = "B";
        }else if (Average >= 60) {
            grade = "C";
        }else if (Average >= 50) {
            grade = "D";
        }else{
            grade = "F";
        }

        System.out.println("\n----------- Result -----------");
        System.out.println("Total Marks = " + total);
        System.out.println("Average Marks = " + Average);
        System.out.println("Grade = " + grade);
    }
}
