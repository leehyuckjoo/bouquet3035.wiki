package Aarray;

import java.util.stream.IntStream;

public class Lotto3_3 {
	public static void main(String[] args) {
		
		int [] nums = IntStream.range(1,46).toArray(); 
		
		for(int i = 0 ; i<6 ; i++) {
			int draw =(int)(Math.random()*(nums.length - i));
			
			int temp ; 
			temp = nums[draw]; 
			nums[draw] = nums[44 - i];
			nums[44 -i] =temp; 
		}
		for(int i= 0 ; i<6 ; i++) {
			System.out.print("\t"+nums[44-i]);
		}
		
	}
}
