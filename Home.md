# Welcome to the Expense-Manager wiki!

## What is Expense Manager?
>In this era, people didn't know where there salary is gone. Always curious to know where they spend their whole salary, what items bought? ,how much total expense in this month? , how many items bought?.
 **Expense Manager** is the app which can list down the total items, total expenses.

**Set Mysql sql_mode _ONLY_FULL_GROUP_BY = "";_**

### Check the Users post request in _PostMan_
1. **/signup**
```
- name
- email
- password
```
2. **/login**
```
- email
- password
```
3. **/addItems**
```
- name
- price
- uid
- dates ( yyyy-mm-dd )
```
4. **/itemList**
```
- uid
```
5. **/totalPrice**
```
- uid
```
6. **/dailyExp**
```
- uid
- dates ( yyyy-mm-dd )
```
7. **/monthlyExp**
```
- uid
- month ( mm )
```
8. **/weeklyExp**
```
- uid
- week
```
9. **/quarterExp**
```
- uid
- quarter
```