# 题目  
https://leetcode-cn.com/problems/list-of-depth-lcci/submissions/

# 踩坑
这道题思路都大相径庭,唯一有一点弯弯绕的地方就是可以倒序遍历,这样创建列表可以节约点时间.   

```c#
public class Solution {
    public ListNode[] ListOfDepth(TreeNode tree) {
        List<ListNode> result = new List<ListNode>();
        if(tree == null ) return result.ToArray();

        Queue<TreeNode> currentNodes= new  Queue<TreeNode>();
        currentNodes.Enqueue(tree);
        int deep=0;
        while(currentNodes.Count>0)
        {
            int n =currentNodes.Count;
            while(n>0)
            {
                var node =currentNodes.Dequeue();
                ListNode target = new ListNode(node.val);
                if(result.Count-1<deep)
                {
                    result.Add(target);
                }
                else
                {
                    var lastNode =result[deep];
                    target.next=lastNode;
                    result[deep]=target;
                }
                if(node.right!=null)
                {
                currentNodes.Enqueue(node.right);
                }
                if(node.left!=null)
                {
                currentNodes.Enqueue(node.left);
                }
                n--;
            }
            deep++;
        }

        return result.ToArray();
    }
    

}
```
# 答案