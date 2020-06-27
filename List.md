链表相关的核心点
# null/nil 异常处理
- remove duplicates from sorted list I/II

# dummy node 哑巴节点 (当有头结点可能的改动的时候使用）
  
# 翻转链表

# 合并两个链表
 
# 找到链表的中间节点
- reverse linked list I/II
- partition list
# 快慢指针

fast 如果初始化为 head.Next 则中点在 slow.Next （这种使用较多）
fast 初始化为 head,则中点在 slow

```
        ListNode fast = head.next, slow = head;
        while (fast != null && fast.next != null) {
            fast = fast.next.next;
            slow = slow.next;
        }
        return slow;
```
- sort list
- reorder list
- linked list cycle I
- linked list cycle II

// 快慢指针相遇后，一个指针回到head，然后一步步相遇；
```
    public ListNode detectCycle(ListNode head) {
        // 这题是个trick，是采用已知方法
        if (head == null || head.next == null) return null;
        
        ListNode fast = head.next, slow = head;

        while (fast != null && fast.next != null) {
            if (fast == slow) {
                // meet each other
                slow = head;
                fast = fast.next;
                while (fast != slow) {
                    fast = fast.next;
                    slow = slow.next;
                }
                return slow;
            }
            fast = fast.next.next;
            slow = slow.next;
        }
        return null;
    }
```
- palindrome linked list


# 典型linked list算法
很多场景都是几个典型linked list的算法叠加解题
- reverse（）
- merge（）
- findMiddle（）

# 插入一个节点到排序链表
# 从一个链表中移除一个节点
- copy list with random point
```
    public Node copyRandomList(Node head) {
        if (head == null) return head;
        
        // insert copy node to the end of cur node
        Node cur = head;
        while (cur != null){
            Node curCopy = new Node(cur.val);
            Node next = cur.next;
            cur.next = curCopy;
            curCopy.next = next;
            cur = cur.next.next;
        }
        
        // copy the cycle
        cur = head;
        while (cur != null){
            cur.next.random = cur.random == null ? null : cur.random.next;
            cur = cur.next.next;
        }
        
        
        Node dummy = new Node(0);
        cur = head;
        dummy.next = cur.next;
        Node newHead = cur.next;
        
        while (cur != null){
            if (cur.next.next == null){
                cur.next = null;
                break;
            }
            cur.next = cur.next.next;
            cur = cur.next;
            newHead.next = cur.next;
            newHead = newHead.next;
        }
        return dummy.next;
    }
```
