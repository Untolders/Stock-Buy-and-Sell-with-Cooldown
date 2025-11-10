Given an array arr[], where the ith element of arr[] represents the price of a stock on the ith day (all prices are non-negative integers). Find the maximum profit you can make by buying and selling stocks such that after selling a stock, you cannot buy again on the next day (i.e., there is a one-day cooldown).

Examples:
```
Input: arr[] = [0, 2, 1, 2, 3]
Output: 3
Explanation: You first buy on day 1, sell on day 2 then cool down, then buy on day 4, and sell on day 5. The total profit earned is (2-0) + (3-2) = 3, which is the maximum achievable profit.
```
```
Input:  arr[] = [3, 1, 6, 1, 2, 4]
Output: 7
Explanation: You first buy on day 2 and sell on day 3 then cool down, then again you buy on day 5 and then sell on day 6. Clearly, the total profit earned is (6-1) + (4-2) = 7, which is the maximum achievable profit.
```
Constraint:
1 ≤ arr.size() ≤ 105
1 ≤ arr[i] ≤ 104

```cpp
class Solution {
  public:
  int solve(int i, int n, int s, vector<int>&arr, vector<vector<int>>&dp){
        if(i>=n) return 0;
        if(dp[i][s]!=-1) return dp[i][s];
        
        int buy=0, sell=0;
        
        if(s==0){
            buy=max(solve(i+1, n, s, arr, dp), (-1)*arr[i]+solve(i+1, n, 1-s, arr, dp));
        }else{
            sell=max(solve(i+1, n, s, arr, dp), arr[i]+solve(i+2, n, 1-s, arr, dp));
        }
        
        return dp[i][s]=max(buy, sell);
        
    }
  
    int maxProfit(vector<int>& arr) {
        // code here
        int n=arr.size();
        vector<vector<int>>dp(n, vector<int>(2, -1));
        return solve(0, n, 0, arr, dp);
    }
};

```

