# firstcod
#include<iostream>
using namespace std;
int main()
{
    cout<<"program start"<<endl;
    int row , column ;
    for(row=1; row<=5; row++){

    
    for(column=1; column<=5; column++){
          if(column>=6-row){
            cout<<"*";
          } 
          else{
            cout<<" ";
          }
    }
     cout<<"\n";    
    }
    cout<<"program end"<<endl;
    return 0;
}
