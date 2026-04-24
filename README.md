# Next-permutation
Given an array of integers nums, rearrange it into the next lexicographically greater permutation. If such a permutation is not possible, rearrange it into the lowest possible order (ascending). The transformation must be done in-place with O(1) extra space.
public class Solution {
    public void nextPermutation(int[] nums) {
        int n = nums.length;
        
        int i = n - 2;
        while (i >= 0 && nums[i] >= nums[i + 1]) {
            i--;
        }
        
        if (i >= 0) {
            int j = n - 1;
            while (nums[j] <= nums[i]) {
                j--;
            }
            
            int temp = nums[i];
            nums[i] = nums[j];
            nums[j] = temp;
        }
        
        reverse(nums, i + 1, n - 1);
    }
    
    private void reverse(int[] nums, int start, int end) {
        while (start < end) {
            int temp = nums[start];
            nums[start] = nums[end];
            nums[end] = temp;
            start++;
            end--;
        }
    }
}
