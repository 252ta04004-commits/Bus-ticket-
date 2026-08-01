#include <stdio.h>

int main() {
    char passengerName[50];
    int age, seats;
    float fare, totalFare;

    printf("===== Bus Ticket Booking System =====\n");

    printf("Enter Passenger Name: ");
    scanf("%s", passengerName);

    printf("Enter Age: ");
    scanf("%d", &age);

    printf("Enter Number of Seats: ");
    scanf("%d", &seats);

    printf("Enter Fare per Seat: ");
    scanf("%f", &fare);

    totalFare = seats * fare;

    printf("\n----- Ticket Details -----\n");
    printf("Passenger Name : %s\n", passengerName);
    printf("Age            : %d\n", age);
    printf("Seats Booked   : %d\n", seats);
    printf("Fare per Seat  : %.2f\n", fare);
    printf("Total Fare     : %.2f\n", totalFare);

    if (age >= 60)
        printf("Note: Eligible for Senior Citizen Discount.\n");
    else
        printf("Booking Status : Confirmed\n");

    return 0;
}
