

class Solution 
{

public:


vector<int>  getRow(int rowIndex){

        vector<int> tmp;
        tmp.clear();
        if (rowIndex == 0){
            tmp.push_back(1);
            return tmp;
        }
        if (rowIndex == 1){
            tmp.push_back(1);
            tmp.push_back(1);
            return tmp;
        }

        if (rowIndex >= 2){
            tmp  = getRow(rowIndex-1);
            vector<int> result_new;
            result_new.push_back(1);

            for (int i = 0; i < tmp.size() - 1 ; i++){
                int one = tmp[i] + tmp[i+1];
                result_new.push_back(one);
            }

            result_new.push_back(1);
            return result_new;  
        }

        return tmp;
    }
};