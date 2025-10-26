# 密码学第二次实验

## 第一题 Padding Oracle Attack

### 题目说明
- 要求解密一个 CBC 工作模式，PKCS\#7 方式填充，AES 加密的挑战密文。为此，你需要访问一个服务器（该服务器能用挑战密钥解密任何你发送的密文），它将返回你发送的密文是否填充正确。
- 该项目的第一步是将挑战密文发送到服务器，并验证您是否收到 “无错误” 消息。一旦你可以做到这一点，其余的是 “只是” 加密…
- 明文转换为 ASCII 时，是可读的英文文本，所以一旦成功恢复明文，便可得知

### 解题思路
#### Byte-at-a-time ECB decryption (Harder)
在加密前，在明文后面添加一段文本（添加之前需要对该文本进行Base64解码）。
文本如下
Um9sbGluJyBpbiBteSA1LjAKV2l0aCBteSByYWctdG9wIGRvd24gc28gbXkg
aGFpciBjYW4gYmxvdwpUaGUgZ2lybGllcyBvbiBzdGFuZGJ5IHdhdmluZyBq
dXN0IHRvIHNheSBoaQpEaWQgeW91IHN0b3A/IE5vLCBJIGp1c3QgZHJvdmUg
YnkK

使用一个恒定未知的密钥，通过ECB模式加密。加密函数格式为：

AES-128-ECB(your-string || unknown-string, random-key)

现在，已知加密函数的接口encrypt(string)，需要解密"unknown-string"。

- 确定 random_bytes 占用的完整块数。我们知道每个块在 AES_ECB 中是独立加密的，并且我们知道 random_bytes 是恒定的。这意味着如果random_bytes 占据了两个完整的块，那么无论我们向 oracle() 发送什么作为输入参数，这些块将始终被加密以生成相同的密文块。即使更改 oracle() 函数的输入也不会改变的密码块数为我们提供了 random_bytes 占用的完整块数。

- 确定 random_bytes 中剩余的字节数。剩余的字节，是random_bytes 末尾的那些字节，它们不占用一个完整的块。例如，如果 AES_ECB 使用的块大小为 4，random_bytes 的大小为 10 ( 2 × 4 + 2 ) (2 \times 4 + 2)(2×4+2)，则 random_bytes 占用 2 个块，剩余的 2 个字节为余数。
为了确定余数，我们首先找到需要添加到密文中的字节数，直到一个新的块（块比完全被 random_bytes 占用的块数大1；在这种情况下，它是第三个块）不改变。当从块大小中减去这个数字时，我们就得到了残差的值。

#### PKCS\#7 padding validation
检查一段文本，是否为有效的PKCS#7填充，如果是，则去掉填充

实现方法:
提取字符串最后一位last_byte，转化为10进制数，即为填充长度paddingCount。
比较字符串的倒数paddingCount的位置上的字符到最后一位是否等于last_byte，如果相等，则为有效填充。

#### CBC bitflipping attacks
首先生成一个随机AES密钥，然后实现两个功能。

- 功能1：对于userdata，在前面添加“comment1=cooking%20MCs;userdata=”，在字符串后面添加 ”;comment2=%20like%20a%20pound%20of%20bacon”，然后对该文本进行填充和加密，返回加密后的结果。对于userdata的内容，不允许存在”;“和”=“。

- 功能2：解密字符串，语法分析查找是否存在”admin=true;“，返回True或False。

如果函数1实现正确，那么不会出现函数2中查找的字符串。

## 第二题 MTC3 AES KEY

### 题目说明
- AES加密模式为CBC，初始化矢量即IV为零，填充为01-00。此外，相应的密钥在身份证件上的机器可读区域（MRZ）等表格中，它与欧洲的电子护照一起使用时并不十分完整.

- 目标是找到以下base64编码消息的明文：9MgYwmuPrjiecPMx61O6zIuy3MtIXQQ0E59T3xB6u0Gyf1gYs2i3K9Jxaa0zj4gTMazJuApwd6+jdyeI5iGHvhQyDHGVlAuYTgJrbFDrfB22Fpil2NfNnWFBTXyf7SDI

- 对于加密，已生成并应用基于基本访问控制（BAC）协议的密钥KENC。对于解密，已经发送了以下字符，从中可以导出KENC（这些字符的编码类型在\[1\]中描述）：12345678 <8 <<< 1110182 <111116？<<<<<<<<<<<<<<< 4

- 在传输过程中丢失了并且突出显示了一个’’？’’。可以在\[2]的帮助下恢复它。为了能够在之后计算密钥KENC，可以找到应用编码的概述\[3\]，\[4\]中的协议和\[5]中的一个例子。

- 在解密之前解码base64代码


### 解题思路
- 根据计算规则得到缺失的一位校验码
- 根据规则得到机读区的信息
- 对机读区信息进行sha1加密，在连接’00000001’，对连续返回的字符串进行sha1,把哈希的结果的0-15和16-32位进行奇偶检验调整，把结果连接作为密钥
- 用AEC-CBC解密，IV为’0’*32
