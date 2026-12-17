# 知卷 · JSP 在线考试系统

## 在本机运行

1. 用 IDEA 打开 D:\项目\exam，选中已有的 Tomcat 9.0.124，运行 exam:war exploded。项目使用 OpenJDK 26、Tomcat 9、MySQL 8。若 IDEA 还显示旧文件，使用“文件 → 从磁盘重新加载”，再重启 Tomcat。
2. 默认访问 http://localhost:8080/exam_war_exploded/ 。若改过 HTTP 端口或应用上下文，以 IDEA 启动日志为准。本项目从 Tomcat 启动，入口为 web/index.jsp。
3. 在本机首次配置页面输入 MySQL 账号、密码和端口。通常端口为 3306。需要建库、建表、写入和读取权限。无需在聊天里提供密码，也无需手动运行 SQL。数据库名称为 exam_course，Navicat 刷新连接即可查看。
4. 默认只在本次运行期间记住连接，重启后重新填写会保留题库和成绩。选择“记住连接”后凭据会以明文保存到当前 CATALINA_BASE 下的 conf/exam-course.properties，请使用专用 MySQL 账号，勿分享此文件。要更换连接，关闭 Tomcat 后移走该文件再启动。
5. 同名数据库中若已有无关表，初始化会停止。请先在 Navicat 备份并确认库的用途，勿直接删除。已有本项目完整数据时只连接，不重复导入。SQL 位于 web/WEB-INF/exam_course.sql，仅供空库首次导入，不要在已初始化的库上重复执行。

也可以单独部署附带的 exam.war。使用 JDK 26 启动 Tomcat 9，把 WAR 放入其 webapps 目录，访问 http://localhost:8080/exam/ 。两种启动方式任选一种。不要同时部署到同一 Tomcat。

## 演示账号

| 角色 | 账号 | 初始密码 |
| --- | --- | --- |
| 管理员 | admin | admin123 |
| 教师 | teacher | teacher123 |
| 学生 | student | student123 |
| 备用学生 | student2 | student2123 |

登录页有演示账号填充按钮。只供本机课程演示。请勿直接开放到公网。实际使用前请修改所有默认密码，并移除演示按钮。

## 答辩演示顺序

1. 管理员登录，查看用户管理，新建教师或学生账号，演示停用、启用和重置密码。
2. 教师登录，从题库管理切换科目、搜索题干，添加题目。选择试卷管理，创建试卷，手动选题或按题型随机抽题。设置时长和各题型分值，保存、预览再发布。建议用 1 分钟小卷演示自动交卷。
3. 学生登录，在考试大厅选择新试卷。点击开始计时，作答后等待“已保存”，刷新并点击继续答题。提交时检查未答提示。交卷后查看得分、筛选错题，打印成绩单。
4. 教师在成绩统计按试卷或学生筛选，查看得分率、及格率和答卷。下线试卷可阻止新增答卷，保留已开始的答卷和历史成绩。

## 业务规则

- 内置 Java、JSP、MySQL 和计算机基础 4 门科目，每科 100 题、3 套示例卷。每卷 20 道单选、10 道多选、10 道判断，默认共 100 分。示例题以概念辨析与应用练习为主，正式使用前请教师审题。
- 教师共享题库和成绩视图。教师可以发布、下线自己创建的试卷，管理员可以管理所有试卷。发布后所有学生都能参加。随机组卷在建卷时抽取，同一套卷所有学生题目相同。
- 每个学生每卷只能提交一次。已出卷题目采用快照，修改原题不会改变已出卷内容。多选必须完全选对，未答、错选或漏选均为零分，达到满分的 60% 即及格。
- 以数据库时间为准，离开页面不会暂停。后台每 10 秒结算到期答卷，服务重启后也会补结算。断网时仅已到达服务器的答案可以保证保留，请避免多窗口同时作答。
- 自动组卷不足时整笔回滚。试卷保存为草稿，需发布后学生才可见。本版本不含主观题、摄像监考、按班级分配和预约开考。

## JSP 多页面结构与答辩导览

项目包含 35 个 JSP 文件，包括共用的页面片段。展开 web/WEB-INF/views 即可查看业务页面。浏览器访问 Servlet 的映射地址，由服务器转发到 JSP。WEB-INF 下的文件不支持直接输入网址访问。

| 访问路径 | 控制器 | JSP 及用途 |
| --- | --- | --- |
| /login | LoginServlet | setup.jsp 连接数据库，login.jsp 登录 |
| /home | HomeServlet | admin、teacher、student 下的 index.jsp 分别显示对应角色的工作台 |
| /user | UserServlet | admin 下的 userList、userAdd、userEdit 负责账号列表、新增、修改姓名与重置密码 |
| /question | QuestionServlet | teacher 下的 questionList、questionAdd、questionEdit、questionFields、subjectAdd 负责题库维护 |
| /paper | PaperServlet | teacher 下的 paperList、paperAdd、paperPreview 负责试卷管理、组卷与预览 |
| /exam | ExamServlet | student 下的 examList 和 exam 负责考试大厅和答题 |
| /score | ScoreServlet | 教师和学生的 scoreList，答卷共用 student 下的 examDetail 与 wrongList |
| /password | PasswordServlet | common/password.jsp 修改登录密码 |
| /logout | LogoutServlet | 注销当前会话并重定向到登录页 |
| /api | ApiServlet | POST 支持自动保存、交卷和原有 JSON 接口，GET 转发到 WEB-INF/report.jsp 打印成绩单 |

### 以题库查询为例讲解 MVC

1. 教师访问 /question，LoginFilter 统一设置字符编码并检查会话。POST 表单还会校验会话中的 csrf 令牌，异步接口校验请求头。
2. PageServlet 取得当前用户，QuestionServlet 校验教师或管理员身份，通过 QuestionDao 查询选定科目的题目，按条件筛选、分页，再用 request.setAttribute 保存数据。
3. PageServlet 通过 getRequestDispatcher 和 forward 转发到 teacher/questionList.jsp。页面用 EL 取值，c:forEach 循环输出题目，c:out 转义题干，c:if 控制分页链接。用 jsp:include 引入公共头部、导航与页尾。
4. 保存题目时，表单向 /question 发出 POST 请求。ExamActions 开启事务，ExamController 校验参数并封装 Question 对象，QuestionDao 执行参数化 SQL，成功后重定向到题库列表。
5. 五个 Java 包分别为 bean、dao、filter、servlet、util。公共数据库代码在 DbUtil，登录密码散列在 PasswordUtil，JSON 输出在 JsonUtil。

### 以学生考试为例讲解页面与后端的分工

考试大厅先用 JSP 输出试卷卡片，学生确认后提交开始考试表单。ExamServlet 根据答卷编号读取数据，student/exam.jsp 循环渲染试题、选项和答题卡。未交卷的响应不包含正确答案和解析。js/exam.js 负责切题、倒计时、保存和交卷，js/common.js 负责筛选、表单联动和操作确认。计时与得分以服务器为准。学生提交后，由 ScoreServlet 转发到 JSP 显示成绩与错题。

## 从旧版升级

原有 MySQL 表结构与数据保持不变，已有数据库不要重复导入 SQL。在 IDEA 中先停止旧 Tomcat，重新构建项目，再启动原有的 exam:war exploded 配置。如果上次没有选择记住数据库连接，重新填写原连接即可。重构前的 app.js 已拆分，样式和图片分别在 web/css、web/images 中。
