---
description: 我在刷题中的理解
---

# 算法-二叉树

二叉树的遍历：

* 前序遍历：根->左->右
* 中序遍历：左->根->右
* 后序遍历：左->右->根

树的遍历：

* 深度优先遍历（DFS)
* 广度优先遍历（BFS）：层序遍历

Leetcode104.二叉树最大深度，给定一个二叉树 `root` ，返回其最大深度（二叉树的 **最大深度** 是指从根节点到最远叶子节点的最长路径上的节点数）

运用深度优先遍历，分别递归算出左右子树的深度，比较出最大值加一便为该二叉树最大深度。

```
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public int maxDepth(TreeNode root) {
        if(root==null)
        {
            return 0;
        }
        else
        {
            int lefth=maxDepth( root.left);
            int righth=maxDepth( root.right);
            //+1,根节点数
            return Math.max(lefth,righth)+1;
        }
    }
    
}
```

暂时发现解二叉树的题大多使用递归。
