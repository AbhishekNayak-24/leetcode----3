# leetcode----3
First  missing positive
//code in C++
class Solution {
    public int firstMissingPositive(int[] nums) {
        int n = nums.length;

        // Step 1: Mark numbers that are out of range or negative
        for (int i = 0; i < n; i++) {
            if (nums[i] <= 0 || nums[i] > n) {
                nums[i] = n + 1; // Mark it with a value outside the range [1, n]
            }
        }

        // Step 2: Use the index as a marker
        for (int i = 0; i < n; i++) {
            int num = Math.abs(nums[i]);
            if (num <= n) {
                nums[num - 1] = -Math.abs(nums[num - 1]); // Mark as negative
            }
        }

        // Step 3: Find the first missing positive
        for (int i = 0; i < n; i++) {
            if (nums[i] > 0) {
                return i + 1; // Index + 1 gives the missing number
            }
        }

        // If all numbers are present, return n + 1
        return n + 1;
    }
}
