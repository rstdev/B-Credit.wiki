[data write procedure](https://www.zybuluo.com/antimoth/note/1038931)

[Contract Interface](https://www.zybuluo.com/antimoth/note/1039485)

[Contract LoanController](https://www.zybuluo.com/antimoth/note/1039492)

[Contract UserLoan](https://www.zybuluo.com/antimoth/note/1039559)

[Contract UserLoanStore](https://www.zybuluo.com/antimoth/note/1039585)

[Contract ControllerRoute](https://www.zybuluo.com/antimoth/note/1039620)

[Contract LoanContractRoute](https://www.zybuluo.com/antimoth/note/1041764)

[Contract UserLoanStoreRoute](https://www.zybuluo.com/antimoth/note/1041781)

合约整理设计思路：
1. Interface作为对外调用的统一接口。包含了controller的绝大部分方法。其含有一个状态变量‘ControllerRoute router;’，用于对controller的合约地址进行管控，以实现对不同版本controller的访问。
2. LoanController是对不同用户使用不用合约存储数据的实现。其含有一个状态变量‘LoanContractRoute router;’，用于对用户的合约地址进行管控，以实现当用户合约发生某些变化时外部Interface无感知。
3. UserLoan是对某一个用户借贷数据存储、读取的实现。其包含状态变量‘UserLoanStoreRoute router;’，用于对用户数据进行管控，当用户借贷数据结构发生变化时，通过设置不同的或增加router来扩展数据。
4. UserLoanStore是数据具体存储的地方，包含存储、读取数据的方法。
5. 整个合约调用应是如下一个流程：Interface -> ControllerRoute -> LoanController -> LoanContractRoute -> UserLoan -> UserLoanStoreRoute -> UserLoanStore.