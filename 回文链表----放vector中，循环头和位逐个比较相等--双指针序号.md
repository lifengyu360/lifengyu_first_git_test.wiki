

class Solution 
{

public:

    bool isPalindrome(ListNode* head) {
        vector<int> vec;
        ListNode *pst = head;
        if ((head == NULL) 
            || (head->next == NULL)) {
            return true;
        }

        while(pst != NULL ){
            vec.push_back(pst->val);
            pst = pst->next;
        } 
        int i = 0,j = 0;
        int i_max = 0, j_min = 0;
        // 1  2  2 1
        if (vec.size()%2 == 0){
            i = 0;
            i_max = vec.size()/2 - 1; //<=  // i_max = 1
            j =     vec.size() -1;                  // j = 2
            j_min = vec.size()/2; //              //j_max= 3
        } else {
            //1 2 3 4 5
            i = 0;
            i_max = vec.size()/2 - 1; //<=
            j     = vec.size() - 1; // <=  
            j_min =  vec.size()/2 +1;     //>=
        }

        for (; j >= j_min, i<= i_max;  j--,i++ ){
            if (vec[i]!= vec[j]){
                return false;
            }
        }

        return true;
    }
};