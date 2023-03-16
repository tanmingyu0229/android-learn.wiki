Java语言实现两数之和的示例代码：
public class TwoSum {
    public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> map = new HashMap<>();
        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];
            if (map.containsKey(complement)) {
                return new int[] { map.get(complement), i };
            }
            map.put(nums[i], i);
        }
        throw new IllegalArgumentException("No two sum solution");
    }
}
在这个示例中，我们使用了哈希表来实现。我们首先创建一个空的哈希表map。然后，我们遍历数组nums。对于每个元素nums[i]，我们计算目标值target与nums[i]的差值complement。如果哈希表map中已经存在complement，那么我们已经找到了两个数字的和等于目标值，我们返回这两个数字的下标。否则，我们将nums[i]和i存储到map中，以便在后面的迭代中查找complement。

如果我们遍历完整个数组nums都没有找到两个数字的和等于目标值，那么抛出IllegalArgumentException异常。

我们可以像这样使用TwoSum类：
int[] nums = {2, 7, 11, 15};
int target = 9;
TwoSum solution = new TwoSum();
int[] result = solution.twoSum(nums, target);
System.out.println(Arrays.toString(result)); // 输出 [0, 1]

在这个示例中，我们使用数组{2, 7, 11, 15}和目标值9来调用twoSum方法。方法返回的结果是一个长度为2的整数数组[0, 1]，表示原始数组中下标为0和下标为1的两个数字的和等于目标值9。我们使用Arrays.toString方法将结果数组转换为字符串并输出
