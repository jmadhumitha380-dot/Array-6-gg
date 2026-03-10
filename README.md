# Array-6-gg
Practice program
class Solution:
    def binarysearch(self, arr, k):
        left = 0
        right = len(arr) - 1
        result = -1
        
        while left <= right:
            mid = (left + right) // 2
            
            if arr[mid] == k:
                result = mid
                right = mid - 1   # move left to find smallest index
            elif arr[mid] < k:
                left = mid + 1
            else:
                right = mid - 1
                
        return result
        
Output:
Input: 
k =
4
arr[] =
1 2 3 4 5
Your Output:
3
