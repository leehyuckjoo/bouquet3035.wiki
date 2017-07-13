package p1;

import java.util.Scanner;

public class DiscomportIndex {

	public static void main(String[] args) {
		Scanner scanner = new Scanner(System.in) ; 
		
		System.out.println("건구 온도를 입력해주세요");
		// TODO Auto-generated method stub
		
		double dry =scanner.nextDouble() ;
		System.out.println("습구 온도를 입력해주세요");
		double wet=scanner.nextDouble() ; 
		
		double index = 0.72 * (dry + wet) + 40.6 ; 
		
		System.out.println(index);

	}

}


