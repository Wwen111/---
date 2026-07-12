---
description: 在解题中对其的理解
---

# 算法-二分查找

二分查找，是一种在有序数组或列表中查找特定元素的算法。使用前提是有序的数组。

基本步骤是定义三个变量，左指针（left）、右指针（right）和中间值（mid）。然后判断目标值和中间值的大小关系。若小于就往左找，right=mid-1；若大于就往右走，left=mid+1；不断缩小范围，直到right>left。

若遇到查找矩阵中target，也可以将矩阵按每行的首尾相接变成数组，然后用二分查找。

例如Leetcode74.搜索二维矩阵，给你一个满足下述两条属性的 `m x n` 整数矩阵：

* 每行中的整数从左到右按非严格递增顺序排列。
* 每行的第一个整数大于前一行的最后一个整数。

给你一个整数 `target` ，如果 `target` 在矩阵中，返回 `true` ；否则，返回 `false` 。

```
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        //矩阵行数
        int m=matrix.length;
        //矩阵列数
        int n=matrix[0].length;
        int left=0;
        int right=m*n-1;
        while(left<=right)
        {
            int mid=(left+right)/2;
            //求矩阵中位置
            int x=matrix[mid/n][mid%n];
            if(x<target)
            {
                left=mid+1;
            }
            else if(x>target)
            {
                right=mid-1;
            }
            else{
                return true;
            }
        }
        return false;
    }
}
```

在解决寻找有序数组中的目标之中，相较于使用暴力解法，二分查找法不仅缩短了代码，还降低了时间复杂度。使用起来也不难，逻辑基本上都差不多。但是他的递归使用方法我还没太掌握。

