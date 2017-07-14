package Aarray;

import java.util.Arrays;
import java.util.stream.IntStream;

public class Lotto1 {

	public static void main(String[] args) {
		int[] lotto = IntStream.range(1, 46).toArray();

		int[] result = new int[6];
		// System.out.println(Arrays.toString(result));

		for (int i = 0; i < 6; i++) {
			int idx = (int) (Math.random() * 45) + 1;

			// check
			int flag = 0;
			for (int j = 0; j < i; j++) {
				if (result[i] == idx) {
					flag = 1;
					break;
				}

			}

			if (flag == 1) {
				i--;
				continue;
			}

			result[i] = lotto[idx];
		}

		System.out.println(Arrays.toString(result));

	}

}