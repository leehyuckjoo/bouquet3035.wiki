Welcome to the bouquet3035 wiki!
package p1;

import java.util.Scanner;

public class Bmi {

	public static void main(String[] args) {
		Scanner scanner = new Scanner(System.in) ;  
		
		double height ,weight ;  // 키 , 몸무게 
		double bmi ;
	
		System.out.print("키를 입력해주세요  >> ");
		height = scanner.nextDouble() ; 
		
		System.out.print("몸무게를 입력해주세요");
		weight = scanner.nextDouble(); 
		
		bmi = weight / Math.pow(height, 2) ;
		
		
		
		
		System.out.println("남자니 ? 여자니 ? ");
		String gender ; 
		gender = scanner.next() ; 
		
		
		if (gender == "남자") {

			if (bmi < 25) {
				System.out.println("살좀쪄 !!!!");
			} else if (bmi >= 25 && bmi < 30) {
				System.out.println("보통이야");
			}else {
				System.out.println("넌 살좀 빼 ");
			}
			System.out.println("Bmi >> "+bmi);
		}
		else {
			
			if (bmi < 25-5) {
				System.out.println("살좀쪄 !!!!");
			} else if (bmi >= 25-5 && bmi < 30-5) {
				System.out.println("보통이야");
			}else {
				System.out.println("넌 살좀 빼 ");
			}
			System.out.println("Bmi >>"+ bmi);	
		}
		
	}

}
