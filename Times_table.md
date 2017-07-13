package p1;

public class Times_table {

	public static void main(String[] args) {

		for (int i = 1; i <= 9; i++) {
			
			for (int j = 1; j <= 9; j++) {	
				System.out.print(j +"*"+i+"\t" );
				if(j == 5 ) {
					System.out.println("");
				}
			}
		}
	}
}
