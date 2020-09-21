# 题目
https://leetcode-cn.com/problems/cong-shang-dao-xia-da-yin-er-cha-shu-iii-lcof/  
**调试代码**  
没有  
# 踩坑
原本可以用Queue的,但是想太复杂了.  

```C#
public class Solution {
    public IList<IList<int>> LevelOrder(TreeNode root) {
        List<IList<int>> results = new List<IList<int>>();
        if(root ==null) return results;

        Stack<TreeNode> StackA = new Stack<TreeNode>();
        Stack<TreeNode> StackB = new Stack<TreeNode>();
        StackA.Push(root);
        bool isRightPre =true;
        while(StackA.Count!=0||StackB.Count!=0)
        {
            isRightPre=!isRightPre;
            var nextPop =StackA.Count!=0?StackA:StackB;
            var nextPush =StackA.Count==0?StackA:StackB;
            List<int> result= new List<int>();
            while(nextPop.Count!=0)
            {
              var node = nextPop.Pop();
              result.Add(node.val);
              var nextPre=isRightPre?node.right:node.left;
              var nextAft=!isRightPre?node.right:node.left;
              if(nextPre!=null)
              {
              nextPush.Push(nextPre);
   
              }
              if(nextAft!=null)
              {
              nextPush.Push(nextAft);

              }
            }
            results.Add(result);

        }
        return results;
    }
} 
```
# 答案 
```c#
public class Solution {
    public IList<IList<int>> LevelOrder(TreeNode root) {
        List<IList<int>> ans = new List<IList<int>>();

        if (root == null)
        {
            return ans;
        }

        Queue<TreeNode> queue = new Queue<TreeNode>();
        queue.Enqueue(root);
        int c;
        TreeNode t;
        List<int> list;
        int n = 1;

        while (queue.Count > 0)
        {
            c = queue.Count;
            list = new List<int>();

            while (c > 0)
            {
                t = queue.Dequeue();

                if (n % 2 == 1)
                {
                    list.Add(t.val);
                }
                else
                {
                    list.Insert(0, t.val);
                }

                if (t.left != null)
                {
                    queue.Enqueue(t.left);
                }

                if (t.right != null)
                {
                    queue.Enqueue(t.right);
                }

                c--;
            }

            ans.Add(list);
            n++;
        }

        return ans;
    }
}
```