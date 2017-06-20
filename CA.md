```
public class Solution {
    public int[] twoSum(int[] nums, int target) {
      int[] result = { 0, 0 };
		if (nums.length >= 2) {
			for (int i = 0; i < nums.length; i++) {
				result[0] = i;
				for (int j = i + 1; j < nums.length; j++) {
					result[1] = j;
					if (nums[i] + nums[j] == target) {
						return result;
					}
				}
			}

		}
		return result;
         
    }
}
```