class Solution {
//先排序 然后连续找两个成对中的最小的即可
public:

    int arrayPairSum(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        int result  = 0;
        for (int i = 0; i <= nums.size()-2; i+=2){
            result += min(nums[i],nums[i+1]);
        }
        return result; 
    }
};