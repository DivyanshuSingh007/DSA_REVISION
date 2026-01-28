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
