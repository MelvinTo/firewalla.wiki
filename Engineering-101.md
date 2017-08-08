# Product Intro
  * https://www.kickstarter.com/projects/firewalla/firewalla-complete-cyber-security-solution-for-you/
# Source code
  * https://github.com/firewalla/firewalla
  * fork source code repository and contribute
# Tools
* Atom (IDE)
  * https://atom.io
* Git
  * https://git-scm.com
* Win32DiskImager
  * https://sourceforge.net/projects/win32diskimager/
* TeamViewer
  * https://www.teamviewer.com/zhcn/credentials/free-for-personal-use/
* 微信
* Putty
* Register github account
# Testing
* Manual TestCases: https://github.com/firewalla/firewalla/blob/master/test/ManualTestCases.md
* NODE_ENV=test mocha test/<test_file>
# Firewalla Setup
1. 插入Micro SD卡
1. 插入网线，网线另一头接入路由器LAN口或交换机
1. USB电源接入MicroUSB接口, 接入后电源灯和网口灯亮起
## Running environment
* Process
  * FireMain
  * FireApi
  * FireKick
  * FireMon
* How to restart components
  * sudo systemctl restart firemain
  * sudo systemctl restart fireapi
  * sudo systemctl restart firekick
  * sudo systemctl restart firemon
* Logs
  * /home/pi/.forever/
# Tips
* N台设备在同一网络的时候需要将其中N-1台设备关闭网络监控功能，防止互相干扰
  * touch /home/pi/firewalla/bin/dev