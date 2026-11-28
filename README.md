Currency Converter in C.
Features: convert between currencies, view rates, update a rate, input validation.
All rates are stored as "units of currency per 1 USD" (sample values, editable).
Conversion: amount_in_USD = amount / rate_from;  result = amount_in_USD * rate_to
 
    #include <stdio.h>
    #include <string.h>
    #include <ctype.h>
 
    #define MAX_CURRENCIES 8
 
    typedef struct {
    char   code[4];     /* e.g. "INR" */
    char   name[24];    /* e.g. "Indian Rupee" */
    double rate;        /* units per 1 USD */
    } Currency;
 
    Currency currencies[MAX_CURRENCIES] = {
    {"USD", "US Dollar",         1.00},
    {"INR", "Indian Rupee",      88.00},
    {"EUR", "Euro",              0.86},
    {"GBP", "British Pound",     0.75},
    {"JPY", "Japanese Yen",      150.00},
    {"AUD", "Australian Dollar", 1.52},
    {"CAD", "Canadian Dollar",   1.38},
    {"AED", "UAE Dirham",        3.67}
    };
 
    /* Read a line and parse a positive number. Returns 1 on success, 0 on failure. */
    int readPositiveDouble(const char *prompt, double *out) {
    char line[64];
    double value;
    printf("%s", prompt);
    if (fgets(line, sizeof(line), stdin) == NULL) return 0;
    if (sscanf(line, "%lf", &value) != 1 || value <= 0) return 0;
    *out = value;
    return 1;
    }
 
    /* Read an integer menu/choice. Returns -1 if invalid. */
    int readInt(const char *prompt) {
    char line[32];
    int value;
    printf("%s", prompt);
    if (fgets(line, sizeof(line), stdin) == NULL) return -1;
    if (sscanf(line, "%d", &value) != 1) return -1;
    return value;
    }
 
    void showCurrencies(void) {
    int i;
    printf("\n  #  Code  Name                 Rate (per 1 USD)\n");
    printf("  -------------------------------------------------\n");
    for (i = 0; i < MAX_CURRENCIES; i++)
        printf("  %d  %-4s  %-20s %10.4f\n", i + 1, currencies[i].code,
               currencies[i].name, currencies[i].rate);
    }
 
    /* Ask the user to pick a currency; returns index 0..MAX-1 or -1 if invalid. */
    int pickCurrency(const char *label) {
    char prompt[64];
    int choice;
    sprintf(prompt, "Select %s currency (1-%d): ", label, MAX_CURRENCIES);
    choice = readInt(prompt);
    if (choice < 1 || choice > MAX_CURRENCIES) return -1;
    return choice - 1;
    }
 
    double convert(double amount, int from, int to) {
    double inUSD = amount / currencies[from].rate;
    return inUSD * currencies[to].rate;
    }
 
    void doConversion(void) {
    int from, to;
    double amount, result;
 
    showCurrencies();
    from = pickCurrency("FROM");
    if (from < 0) { printf("Invalid choice.\n"); return; }
    to = pickCurrency("TO");
    if (to < 0)   { printf("Invalid choice.\n"); return; }
    if (!readPositiveDouble("Enter amount: ", &amount)) {
        printf("Invalid amount. Enter a number greater than 0.\n");
        return;
    }
    result = convert(amount, from, to);
    printf("\n  %.2f %s = %.2f %s\n", amount, currencies[from].code,
           result, currencies[to].code);
    }
 
    void updateRate(void) {
    int idx;
    double newRate;
 
    showCurrencies();
    idx = pickCurrency("the");
    if (idx < 0) { printf("Invalid choice.\n"); return; }
    if (idx == 0) { printf("USD is the base currency and cannot be changed.\n"); return; }
    if (!readPositiveDouble("Enter new rate (units per 1 USD): ", &newRate)) {
        printf("Invalid rate.\n");
        return;
    }
    currencies[idx].rate = newRate;
    printf("Rate for %s updated to %.4f\n", currencies[idx].code, newRate);
    }
 
    int main(void) {
    int choice;
 
    printf("=====================================\n");
    printf("        CURRENCY CONVERTER\n");
    printf("=====================================\n");
 
    do {
        printf("\n1. Convert currency\n");
        printf("2. View exchange rates\n");
        printf("3. Update an exchange rate\n");
        printf("4. Exit\n");
        choice = readInt("Enter your choice: ");
 
        switch (choice) {
            case 1: doConversion();  break;
            case 2: showCurrencies(); break;
            case 3: updateRate();    break;
            case 4: printf("Thank you for using the converter!\n"); break;
            default: printf("Invalid choice. Please enter 1-4.\n");
        }
    } while (choice != 4);
 
    return 0;
    }
