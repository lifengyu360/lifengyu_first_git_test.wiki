class Solution {

public:

    ListNode *getIntersectionNode(ListNode *headA, ListNode *headB) {


        ListNode * headA_tmp = headA;
        ListNode * headB_tmp = headB;
        bool A_flag =false;
        bool B_flag =false;
        while ((headA_tmp != NULL) 
                 &&(headB_tmp != NULL)){
            if (headA_tmp == headB_tmp) return headA_tmp; 
            headA_tmp = headA_tmp->next;
            headB_tmp = headB_tmp->next;
            if (!A_flag && (!headA_tmp)) {
                headA_tmp = headB;
                A_flag = true;
            }
            
            if (!B_flag && (!headB_tmp)) {
                headB_tmp = headA;
                B_flag = true;
            }
        }
        
        return NULL;
    }
};