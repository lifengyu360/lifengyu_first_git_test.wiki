1. 快速排序

int AdjustArray(int *s, int l, int r) //返回调整后基准数的位置
{
    int i = l, j = r;
    int x = s[l]; //s[l]即s[i]就是第一个坑
***

    while (i < j)
    {
        // 从右向左找小于x的数来填s[i]
        while(i < j && s[j] >= x) 
            j--;  
        if(i < j) 
        {
            s[i] = s[j]; //将s[j]填到s[i]中，s[j]就形成了一个新的坑
            i++;
        }
 
        // 从左向右找大于或等于x的数来填s[j]
        while(i < j && s[i] < x)
            i++;  
        if(i < j) 
        {
            s[j] = s[i]; //将s[i]填到s[j]中，s[i]就形成了一个新的坑
            j--;
        }
    }
    //退出时，i等于j。将x填到这个坑中。
    s[i] = x;
 
    return i;
}

void quick_sort1(int *s, int l, int r)
{
    if (l < r)
    {
        int i = AdjustArray(s, l, r);//先成挖坑填数法调整s[]
        quick_sort1(s, l, i - 1); // 递归调用 
        quick_sort1(s, i + 1, r);
    }
}

=====================================================================================================================================================================
2。 冒泡排序
    vector<int> getLeastNumbers(vector<int>& arr, int k) {
        vector<int> result;
         for(int i = 0; i < arr.size(); i++){
             int find_index = 0;
             for (int j = 0; j < arr.size() - i; j++){
                 if (arr[j] > arr[find_index]) {
                     find_index = j; 
                 } 
             }
            int tmp = arr[find_index];
            arr[find_index] =  arr[arr.size() - i -1] ;
            arr[arr.size() - i -1] = tmp;
         }

        for (int i = 0;  i < k; i++) { 
             result.push_back(arr[i]);
        }
        return result;
       
    }
=====================================================================================================================================================================

2. 选择排序
    //选择排序  每次选择一个最新的
    vector<int> sortArray(vector<int>& nums) {
        for (int i = 0; i < nums.size(); i++){
            int min = i;
            
            for (int j = i; j < nums.size(); j++) {
                if (nums[j] < nums[min]) {
                   min = j; 
                }
            }
            int tmp  = nums[i];
            nums[i] = nums[min];
            nums[min]  = tmp;
        }

        return nums;
 
    }

3. 选择排序new
  //选择排序  每次选择一个最新的
    vector<int> sortArray(vector<int>& nums) {
        int begin = 0;
        int end   = nums.size() -1;

        for (int i = 0; i < nums.size()/2; i++){
            if (begin >= end ){
                //printf("========  break  begin = %d, end = %d \n", begin, end);
                break;
            }
            int min_index = begin;
            int max_index = begin;
            for (int j = begin; j <= end; j++){
                if (nums[min_index] > nums[j]){
                    min_index = j;
                }

                if (nums[max_index] < nums[j]) {
                     max_index = j;
                }
            } 
            
            if (min_index == max_index){
                break;
            }

            //更换最小
            int tmp = nums[begin];
            nums[begin] = nums[min_index];
            nums[min_index] = tmp;

            //更换最大
            if (max_index == begin){
                max_index = min_index;
            }

            tmp = nums[end];
            nums[end] = nums[max_index];
            nums[max_index] = tmp;
            //printf("========   max =  %d, min = \n", nums[end], nums[begin]);
            begin++;
            end--;
        
        }

        return nums;
 
    }

======================================================================================================================================================================================================
4。 插入排序
class Solution {
   public int[] sortArray(int[] nums) {
       insertSort(nums);
       return nums;
   }

   public static void insertSort(int[] arr) {
       // 从第二个数开始，往前插入数字
       for (int i = 1; i < arr.length; i++) {
           int currentNumber = arr[i];
           int j = i - 1;
           // 寻找插入位置的过程中，不断地将比 currentNumber 大的数字向后挪
           while (j >= 0 && currentNumber < arr[j]) {
               arr[j + 1] = arr[j];
               j--;
           }
           // 两种情况会跳出循环：1. 遇到一个小于或等于 currentNumber 的数字，跳出循环，currentNumber 就坐到它后面。
           // 2. 已经走到数列头部，仍然没有遇到小于或等于 currentNumber 的数字，也会跳出循环，此时 j 等于 -1，currentNumber 就坐到数列头部。
           arr[j + 1] = currentNumber;
       }
   }
}
======================================================================
5. 堆排序(先构建一个堆，然后拿掉0个元素，继续调整堆，直到拿完所有的元素)
public static void heapSort(int[] arr) {
    // （1）构建初始大顶堆
    buildMaxHeap(arr);
    for (int i = arr.length - 1; i > 0; i--) {
        // 将最大值放到数组最后
        exchange(arr, 0, i);
        // 调整剩余数组，使其满足大顶堆
        maxHeapify(arr, 0, i);
    }
}

// 构建初始大顶堆
public static void buildMaxHeap(int[] arr) {
    // 从最后一个非叶子结点开始调整大顶堆，最后一个非叶子结点的下标就是 arr.length / 2-1
    for (int i = arr.length / 2 - 1; i >= 0; i--) {
        maxHeapify(arr, i, arr.length);
    }
}

// 调整大顶堆，第三个参数表示剩余未排序的数字的数量，也就是剩余堆的大小
private static void maxHeapify(int[] arr, int i, int heapSize) {
    // 左子结点下标
    int l = 2 * i + 1;
    // 右子结点下标
    int r = l + 1;
    // 记录根结点、左子树结点、右子树结点三者中的最大值下标
    int largest = i;
    // 与左子树结点比较
    if (l < heapSize && arr[l] > arr[largest]) {
        largest = l;
    }
    // 与右子树结点比较
    if (r < heapSize && arr[r] > arr[largest]) {
        largest = r;
    }
    if (largest != i) {
        // 将最大值交换为根结点
        exchange(arr, i, largest);
        // 再次调整交换数字后的大顶堆
        maxHeapify(arr, largest, heapSize);
    }
}
// 交换元素
private static void exchange(int[] arr, int i, int j) {
    int temp = arr[i];
    arr[i] = arr[j];
    arr[j] = temp;
}




==================================================================================

秒杀系统   https://www.cnblogs.com/andy-zhou/p/5364136.html
知识点：
1. 独立部署： 将秒杀系统独立部署，甚至使用独立域名，使其与网站完全隔离。
2. 详情页静态化： 重新设计秒杀商品页面，不使用网站原来的商品详细页面，页面内容静态化，用户请求不需要经过应用服务。
3. 网络带宽： 因为秒杀新增的网络带宽，必须和运营商重新购买或者租借。为了减轻网站服务器的压力，需要将秒杀商品页面缓存在CDN，同样需要和CDN服务商临时租借新增的出口带宽
4. 作弊提前下单：因为秒杀新增的网络带宽，必须和运营商重新购买或者租借。为了减轻网站服务器的压力，需要将秒杀商品页面缓存在CDN，同样需要和CDN服务商临时租借新增的出口带宽 	 	
5. 1）同一个uid，限制访问频度，做页面缓存，x秒内到达站点层的请求，均返回同一页面
   2）同一个item的查询，例如手机车次，做页面缓存，x秒内到达站点层的请求，均返回同一页面 如此限流，又有99%的流量会被拦截在站点层。
6. 1）对于写请求，做请求队列，每次只透过有限的写请求去数据层，如果均成功再放下一批，如果库存不够则队列里的写请求全部返回“已售完”
   2）对于读请求，还用说么？cache来抗，不管是memcached还是redis，单机抗个每秒10w应该都是没什么问题的；

7. 高并发下的数据安全
（1）FIFO队列思路 （2） 乐观锁思路 都是采用带版本号（Version）更新
8. 同一个账号，一次性发出多个请求 
在程序入口处，一个账号只允许接受1个请求，其他请求过滤。
9. 请求接口的合理设计 数据库异步写入
接口的后端存储使用内存级别的操作会更好一点。仍然直接面向MySQL之类的存储是不合适的，如果有这种复杂业务的需求，都建议采用异步写入。

10。 数据库设计
1. 数据库分库：
（1）范围range 简单，容易扩展缺点：各库压力不均（新号段更活跃） （2）hash哈希 简单，数据均衡，缺点：迁移麻烦（2库扩3库数据要迁移 （3）路由服务 灵活性强，业务与路由算法解耦缺点：每次访问数据库前多一次查询
  分组解决“可用性”问题，分组通常通过主从复制的方式实现


短链接系统












 







