评论:
两种方法。
1.手动进入Settings -> Accessibility -> Quick Boot然后关闭。（如有需要可以后面enable）
2.修改位于ProjectConfig.mk文件中，设置MTK_IPO_SUPPORT = no 以及MTK_IPOH_SUPPORT = no。编译bin档下载到手机。（如有需要可以enable。）