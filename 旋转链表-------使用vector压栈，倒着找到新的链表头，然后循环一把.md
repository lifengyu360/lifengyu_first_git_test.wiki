给定一个链表，旋转链表，将链表每个节点向右移动 k 个位置，其中 k 是非负数。
class Solution 
{

public:

    ListNode* rotateRight(ListNode* head, int k) {
        if ((head == nullptr)
            || (head->next == nullptr)||(k==0)){
            return head;
        }
        
        vector <ListNode *> all;
        ListNode *pst = head;
        while(pst!=NULL){
           all.push_back(pst);
           pst = pst->next;
        }
        int index = all.size() - 1; 
        
        //找到序号 就是找到链表头
        while(k > 1 ){
            if (index  == 0) {
                index = all.size() - 1;
            }else {
                index = index - 1;
            }
            k--;
        }

        ListNode *head_new = all[index];
        ListNode* tail = head_new;
        while (tail->next!= NULL){
            tail = tail->next;
        }
        tail->next = head;
        while (head->next != head_new){
             head = head->next;
        }
        head->next = NULL;

        

        return head_new;


    }
};