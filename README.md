b002. 數值的統計







#include <iostream>
#include <string>
using namespace std;

int main()
{
    string str="";
    int n = 0;
    int maximum = 0;
    int minimum = 0;
    int greater = 0;
    int smaller = 0;
    
    do
    {
        cin >> str;
        if (str!="-9999")
        {
            n = stoi(str);
            if (n > maximum)
                maximum = n;
            if (n < minimum)
                minimum = n;
            if (n >= 0)
              greater++;
            else 
              smaller++;
        }
    } while (str!="-9999");
    std::cout << maximum << "," << greater << "," << smaller <<endl;
    return 0;
}
