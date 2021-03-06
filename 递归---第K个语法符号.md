在第一行我们写上一个 0。接下来的每一行，将前一行中的0替换为01，1替换为10。

给定行数 N 和序数 K，返回第 N 行中第 K个字符。（K从1开始）



class Solution 
{

public:
  
  int kthGrammarSub(int N, int K){
        if (N == 1){
            return 0; 
        }
        
        if (N == 2){
            if (K==1){
                return 0;
            }
            
            if (K==2){
                return 1;
            }
        }

        int tmp = kthGrammarSub(N-1,  (K+1)/2);
        if (tmp == 0){
            //偶数
            if (K%2==0){
                return 1;
            } else{
                return 0;
            }
        }

        //if (tmp == 1){
            //偶数
            if (K%2==0){
                return 0;
            } else{
                return 1;
            }
        //}
    }

    int kthGrammar(int N, int K) {
        int result = kthGrammarSub(N, K);
        return result;
    }
};