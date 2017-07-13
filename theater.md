package p1;

public class Theater_ticket {

	public static void main(String[] args) {
		double ticket_price = 5.0; // # 티켓 가격
		double num_customer = 200;// #평균 200명의 손님ㅍ
		double basic_cost = 120.0;// # 기본비용 (상영당)
		double per_cost = 0.5;// # 명당 0.5 달러 증가

		double plus_cost, minus_cost, total = 0;

		double total_result = total;
		double ticket_price_result = ticket_price;
		double num_customer_result = num_customer;

		while (true) {
			plus_cost = ticket_price * num_customer;
			minus_cost = basic_cost + (per_cost * num_customer);
			total = plus_cost - minus_cost;
			ticket_price = ticket_price - 0.1;
			num_customer = num_customer + 15;
		
			if (ticket_price < 1) {
				System.out.println("total:" + total + "ticket_price:" + ticket_price + "num_customer:" + num_customer);
				break;
			}
		}
	}
