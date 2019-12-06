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
TODO:将service里实现功能的函数在此处阐述一下
主要包括 内部逻辑设置和输出情况说明
select_or_cancel():选课/退课函数，实现选退课功能，执行一次进行选课操作或者已选课情况
下进行退课操作，同时通过执行时检查该门课程人数和教室上限来，对选课申请自动驳回和撤销自动驳回操作
没写完...

### import_service