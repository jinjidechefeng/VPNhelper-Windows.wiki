Welcome to the VPNhelper-Windows wiki*!

En-US:The L2TP connection failed because the security layer in the initialization with the remote computer check XXXXXXX problems can be solved using this method.
1. Open the registry (Win+R, type regedit to confirm) and find the registry subkey: HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\Rasman\Parameters
2. Change the AllowL2TPWeakCrypto value to 1, AllowPPTPWeakCrypto value to 1, and ProhibitIpSec value to 1. (If not, create a new DWORD value)
3. Find the registry again: HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\PolicyAgent
4. Modify the AssumeUDPEncapsulationContextOnSendRule value is 1 (if not create a new DWORD value)
5. Open the service (Win+R, type services.msc to confirm), Routing and Remote Access, All the IPsec Policy agents starting with R, such as Remote Access Connection Manager, are started. (Regardless of the started ones, the right-click property can be changed to automatic, so there is no need to start them every time.)
6. Restart the connection
*This solution is not the project is original, it is reproduced in the network (https://blog.csdn.net/laoziyaonitian/article/details/121203459)

Zh-cn:L2TP连接失败，因为安全层在初始化与远程计算机的检查XXXXXXX问题 都可以使用本方法解决。
1.打开注册表（Win+R，键入regedit确认），找到注册表子项︰HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\Rasman\Parameters
2.修改 AllowL2TPWeakCrypto 值为 1，修改AllowPPTPWeakCrypto值为1，修改ProhibitIpSec 值为1。（没有的话新建一个 DWORD 值）
3.再找到注册表：HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\PolicyAgent
4.修改 AssumeUDPEncapsulationContextOnSendRule 值为 1 （没有的话新建一个 DWORD 值）
5.打开服务（Win+R，键入services.msc确认），把 Routing and Remote Access，Remote Access Connection Manager 等带R开头的和 IPsec Policy Agent 全部都启动起来（已启动的不管，右键属性可以改为自动，就不用每次都启动了）
6.重启再连接  
＊本解决方法并非本项目原创，而是转载于网络（https://blog.csdn.net/laoziyaonitian/article/details/121203459）