# This is a Search of Part 3:
Section 1:allinone function/allinone函数

Section 2:calculator.py file's functions/calculator.py文件中的函数

Section 3:math_cal_py.py file's functions/math_cal_py.py文件中的函数

Section 4:xiaogongju.py file's functions/xiaogongju.py文件中的函数

Section 5:tuxing_cal.py file's funtions/tuxingcal.py文件中的函数

Section 6:erfenchazhao.py file's functions/erfenchzhao_py.py文件中的函数

Section 7:numbertochinese.py file's functions/numbertochinese.py文件中的函数

Section 8:lotterytickets.py file's functions/lotterytickets.py文件中的函数
# 正文

## Section 1-allinone function

allinone(fuwu:str,mode:int,*args)

一般情况下会返回正确结果，若参数有问题，会报错或返回错误信息

*args参数建议为元组或字典形式传入

在后续章节中，将介绍各功能所需的参数及返回值

## Section 2-calculator.py file's functions
### 1、华氏度摄氏度转换
FtemporCtemp(mode:str,FtemporCtemp:float) -> float
参数：需转换的摄氏度或华氏度，以float形式传入！！！
模式：二选一："℃to℉" / "℉to℃" 否则报错 
### 2、货币交换
duihuan(mode:int,money:float) -> float
参数：需兑换的金额，以float形式传入！！！
模式：1-16中的整数（1：CNY->USD , 2:CNY->JPY , 3:USD->CNY , 4:USD->JPY , 5:JPY->CNY , 6:JPY->USD , 7:MOP->CNY , 8:CNY->MOP , 9:HKD->CNY , 10:CNY->HKD , 11:TWD->CNY , 12:CNY->TWD , 13:GBP->CNY , 14:CNY->GBP , 15:EUR->CNY , 16:CNY->EUR）
