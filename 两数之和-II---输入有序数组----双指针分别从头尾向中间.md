class Solution {

public:

    vector<int> twoSum(vector<int>& numbers, int target) {
        int i = 0, j = numbers.size() - 1;
        vector<int> ret;
        while(i < j){
            int reulst = numbers[i] + numbers[j];
            if (reulst > target)j--;
            if (reulst < target)i++;
            if(reulst == target){
                ret = {i+1,j+1};
                return ret;
            }
        }
        return ret;
    }
};