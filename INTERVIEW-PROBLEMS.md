## 1. [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/)

To merge the two sorted arrays nums1 and nums2 into nums1 in non-decreasing order, we can utilize a two-pointer technique that runs in O(m + n) time complexity. The idea is to start from the end of both arrays and fill nums1 from the end to the beginning. This approach ensures that we don't overwrite any elements in nums1 that we haven't yet processed.

Here's how you can implement this in JavaScript:

```jsx
function merge(nums1, m, nums2, n) {
    // Pointers for nums1 and nums2
    let p1 = m - 1;
    let p2 = n - 1;
    // Pointer for the end of nums1
    let p = m + n - 1;

    // Iterate while there are elements to be compared in nums1 and nums2
    while (p1 >= 0 && p2 >= 0) {
        if (nums1[p1] > nums2[p2]) {
            nums1[p] = nums1[p1];
            p1--;
        } else {
            nums1[p] = nums2[p2];
            p2--;
        }
        p--;
    }

    // If there are remaining elements in nums2, copy them
    while (p2 >= 0) {
        nums1[p] = nums2[p2];
        p--;
        p2--;
    }
}

```