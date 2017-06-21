# Welcome to the Expense-Manager wiki!

## What is Expense Manager?
>In this era, people don't know where there income is going.We always curious to know where we spend our whole income, what items we bought? ,What's the total expense? , how many items we bought?.
 **Expense Manager** is the app which can list down the total items, total expenses in quarterly, yearly, monthly or even daywise.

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