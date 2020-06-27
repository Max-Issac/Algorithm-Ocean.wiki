链表相关的核心点
# null/nil 异常处理
- remove duplicates from sorted list I/II

# dummy node 哑巴节点 (当有头结点可能的改动的时候使用）
- reverse linked list I/II
- partition list
# 快慢指针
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


插入一个节点到排序链表
从一个链表中移除一个节点
翻转链表
合并两个链表
找到链表的中间节点