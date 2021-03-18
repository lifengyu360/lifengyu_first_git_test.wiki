给你一个链表，删除链表的倒数第 n 个结点，并且返回链表的头结点。


class Solution {

public:

    ListNode* removeNthFromEnd(ListNode* head, int n) {

        ListNode *fast = head;
        ListNode *slow = head;
        ListNode node_local;
        node_local.next = head;
        ListNode *pre_slow = &node_local; 

        int n_tmp = n;
        while ((fast!= nullptr) &&(n_tmp > 1)) {
            fast = fast->next;
            n_tmp--;
            //cout << " n_tmp = " << n_tmp <<endl;
        }

        while(fast != nullptr ){
            if (nullptr == fast->next){
                break;
            }
 
            fast = fast->next;
            slow = slow->next;
            pre_slow = pre_slow->next;
        }
        pre_slow->next = slow->next;

        delete slow;
        return node_local.next;

    }
};