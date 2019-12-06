# 用java web实现简单的选课系统
## 系统输入数据流设计
### 管理员一键导入
Excel表:
department.xlxs:院系信息表(跟department数据库表属性一致)
teacher.xlxs:教师信息表 (跟teacher数据库表属性一致)
student.xlxs:学生信息表(跟student表属性一致)
course.xlxs:开设课程表
## service层实现
### course_service
select_or_cancel():选课/退课函数，实现选退课功能，执行一次进行选课操作或者已选课情况下进行退课操作，同时通过执行时检查该门课程人数和教室上限，对选课申请自动驳回和撤销自动驳回操作。返回1表示操作成功，0表示失败。  
apply(): 申请函数，实现提交申请功能。会检查是是否退了该课。返回同上。  
confirm_apply():同意申请，实现批准选课申请的功能。会检查申请是否符合条件，满足要求才能通过。通过后自动为学生选课。返回同上。  
refuse()：驳回申请，简单的驳回申请功能，将申请的状态改为被手动驳回。返回同上。
### import_service