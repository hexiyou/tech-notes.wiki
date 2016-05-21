1. 在IOS8下，想使td不换行，使用```word-break: keep-all;```不起作用
   必须在td上使用``` nowrap="nowrap"```来保证强制不换行

2. table必须使用``` cellspacing="0" cellpadding="0" ```取消掉，不然单元格与内容之间会有默认的间距

3. 第一个td不换行，第二个占据剩下的所有空间，可以给第二个td设置```width:100%```