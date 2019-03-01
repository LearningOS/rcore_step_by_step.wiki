解决方案：将 main.rs 中的 **pub extern "C" fn main()** 改为 **pub extern "C" fn _start()**。

> 适用于 Linux 和 MacOS ，未在 Windows 中测试。