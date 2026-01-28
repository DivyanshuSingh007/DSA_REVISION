# DSA_REVISION


#ARRAYS


!!Q : Subarray Sum equals K
  class Solution {
    public int subarraySum(int[] nums, int k) {
        Map<Integer, Integer> prefix = new HashMap<>();
        prefix.put(0, 1);
        int sum = 0, cnt = 0;
        for(int num : nums){
            sum += num;
            if(prefix.containsKey(sum - k)){
                cnt += prefix.get(sum - k);
            }
            prefix.put(sum, prefix.getOrDefault(sum, 0) + 1);
        }
        return cnt;
    }
}

!!Q : Length of longest subarray sum equals k
// User function Template for Java

class Solution {
    public int longestSubarray(int[] arr, int k) {
        // code here
        Map<Integer, Integer> prefixSum = new HashMap<>();
        int sum = 0, longest = 0;
        for(int i = 0 ; i < arr.length; i++){
            sum += arr[i];
            if(sum == k){
                longest = Math.max(longest, i + 1);
            }
            if(prefixSum.containsKey(sum - k)){
                longest = Math.max(longest, i - prefixSum.get(sum - k));
            }
            if(!prefixSum.containsKey(sum)) prefixSum.put(sum, i);
        }
        return longest;
    }
}

