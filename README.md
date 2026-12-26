
#include <stdio.h>

struct Bank
{
    int accno;
    char name[30];
    float balance;
};

int main()
{
    struct Bank b[50];
    int choice, n = 0, i, acc, found;
    float amount;

    do
    {
        printf("\n1.Create Account");
        printf("\n2.Display Account");
        printf("\n3.Search Account");
        printf("\n4.Deposit Money");
        printf("\n5.Withdraw Money");
        printf("\n6.Exit");

        printf("\nEnter choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1:
                printf("Enter account number: ");
                scanf("%d", &b[n].accno);

                printf("Enter name: ");
                scanf("%s", b[n].name);

                printf("Enter balance: ");
                scanf("%f", &b[n].balance);

                n++;
                printf("Account created!");
                break;

            case 2:
                for(i = 0; i < n; i++)
                {
                    printf("\n%d %s %.2f",
                    b[i].accno, b[i].name,
                    b[i].balance);
                }
                break;

            case 3:
                printf("Enter account number: ");
                scanf("%d", &acc);

                found = 0;

                for(i = 0; i < n; i++)
                {
                    if(b[i].accno == acc)
                    {
                        printf("%s %.2f",
                        b[i].name, b[i].balance);
                        found = 1;
                    }
                }

                if(found == 0)
                    printf("Account not found");
                break;

            case 4:
                printf("Enter account number: ");
                scanf("%d", &acc);

                for(i = 0; i < n; i++)
                {
                    if(b[i].accno == acc)
                    {
                        printf("Enter amount: ");
                        scanf("%f", &amount);

                        if(amount > 0)
                            b[i].balance += amount;
                        else
                            printf("Invalid amount");
                    }
                }
                break;

            case 5:
                printf("Enter account number: ");
                scanf("%d", &acc);

                for(i = 0; i < n; i++)
                {
                    if(b[i].accno == acc)
                    {
                        printf("Enter amount: ");
                        scanf("%f", &amount);

                        if(amount > 0 && amount <= b[i].balance)
                            b[i].balance -= amount;
                        else
                            printf("Invalid amount or insufficient balance");
                    }
                }
                break;

            case 6:
                printf("Thank you!");
                break;

            default:
                printf("Invalid choice");
        }

    } while(choice != 6);

    return 0;
}
