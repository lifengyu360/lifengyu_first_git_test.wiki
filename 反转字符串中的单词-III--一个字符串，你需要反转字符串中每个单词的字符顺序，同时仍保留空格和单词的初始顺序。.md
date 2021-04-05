class Solution {

public:


    void exchange(string &s, int begin, int end){

        while(begin < end){
            swap(s[begin],  s[end]);
            begin++;
            end--;
        }
    }

    string reverseWords(string s) {
        //string result;
        int begin = 0, end = 0;

        for (int i = 0; i < s.size(); i++){
            if (s[i] == ' ') {
                exchange(s, begin, i - 1);
                begin = i+1;
                continue;
            }

            if (i == (s.size() -1 ) ) {
                exchange(s, begin, i);
            }


        }
        return s;
    }
};