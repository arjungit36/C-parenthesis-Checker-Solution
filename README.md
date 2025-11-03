# C-parenthesis-Checker-Solution
#include <stack>
#include <string>
using namespace std;

class Solution {
public:
    bool isBalanced(string& s) {
        if (s.length() <= 1) {
            return false;
        }

        stack<char> st;

        for (int i = 0; i < s.length(); i++) {
            char ch = s[i];
            
            if (ch == '[' || ch == '{' || ch == '(') {
                st.push(ch);
            } else {
                if (st.empty()) {
                    return false;
                }

                char top = st.top();
                st.pop();

                if ((ch == ')' && top != '(') ||
                    (ch == '}' && top != '{') ||
                    (ch == ']' && top != '[')) {
                    return false;
                }
            }
        }

        return st.empty();
    }
};
