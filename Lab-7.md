# Лабораторная работа #7. Внедрение ассемблерных подпрограмм в программы высокого уровня

#### ЗАДАНИЕ
СОСТАВИТЬ КОНСОЛЬНУЮ ПРОГРАММУ `Turbo Delphi`, ВЫЗЫВАЮЩУЮ ГЛАВНУЮ АССЕМБЛЕРНУЮ ПРОЦЕДУРУ START (её подготовить в файле `PPSTART.ASM`), КОТОРАЯ ОРГАНИЗУЕТ ПРОВЕРКУ РАБОТЫ ДРУГИХ АССЕМБЛЕРНЫХ ПОДПРОГРАММ. 
ВСЕ ПОДПРОГРАММЫ СОСТАВИТЬ ПО СОГЛАШЕНИЯМ `Turbo Pascal`  в ОТДЕЛЬНЫХ ФАЙЛАХ.<br>

1. Составить подпрограмму с заголовком
   `Procedure SetCler (var A: LONGWORD; N:LONGWORD; P:LONGWORD=1)`
выполняющую установку разряда `N` битовой строки `S` 
в ноль, если `P=0`, или в единицу,если `P` не задан или не равен `0`. <br>
2.  Составить подпрограмму с заголовком
      `Function Count (const S: LONGWORD; L:LONGWORD): LONGWORD`
возвращающую число единиц битовой строки `S` длины `L`. <br>
3.  Составить подпрограмму с заголовком
   `Procedure A_B (var A: LONGWORD; const B:LONGWORD; L:LONGWORD)`
выполняющую вычитание битовых строк `A:=A \ B` длины `L`. <br>

Использовать эти подпрограммы для выполнения соответствующих работ над битовыми строками из 38 разрядов, объявленными с помощью директив DD.

#### ПОРЯДОК РАБОТ
1. Запустить `Turbo Delphi`,  выбрать `File\New\Console Application…`, сохранить проект в папке ИмяПроекта, на вкладке редактора программы набрать <br>

       {$L PPSTART.OBJ}
       PROCEDURE START; EXTERNAL;
       begin
       ASM
       CALL START
       END;
       END.

Где `PPSTART.OBJ` – объектный файл главной ассемблерной подпрограммы с именем `START`, из которой в дальнейшем будут вызываться другие подпрограммы, которые должны быть подготовлены в отдельных файлах.<br>

2.  Подготовить в папке проекта программой Блокнот файл `PPSTART.ASM` с основной подпрограммой с одной командой `RET` и данными для отладки (окончательный текст см. ниже), открыть окно Командной строки и сделать текущей папку проекта, получить объектный модуль `PPSTART.OBJ`, выполнив команду

        D:TEMP\Tasm32 /La PPSTART.ASM 

Где предполагается, что ассемблер `Tasm32.exe` будет предварительно скопирован в папку `D:TEMP`, а ключ `/La` нужен для создания листинга. <br>

3.  В окне `Turbo Delphi` выполнить команду `Project\Build`, устранить синтаксические ошибки. <br>

4. Выполнить трассировку, открыв после первого шага вкладку `CPU`, отображающую дизассемблированный код, регистры, стек и память, командой `View\Debug Windows\CPU`. Отладить программу.

Добавить в проект п\п `COUNT` из файла `COUNT.ASM`, составить подпрограмму `COUNT` в файле `COUNT.ASM`, получить `COUNT. OBJ`, добавить в код `Turbo Delphi` перед 

       begin
        {$L COUNT .OBJ}   
       FUNCTION COUNT:LONGWORD ; EXTERNAL; 

и в файл `PPSTART.ASM` перед `RET`

        PUSH OFFSET S1    
       PUSH L    
       CALL COUNT

Выполнить отладку функции `COUNT`. <br>
Подобным образом последовательно добавить в проект и отладить подпрограмму `SetCler` из файла `SetCler.ASM` (два вызова в п\п `START`, см ниже) и подпрограмму `A_B` из файла `A-B. ASM` (один вызов в п\п `START`).
Результаты выполнения подпрограмм проверять средствами отладки `Turbo Delphi`.

#### <ins>ЗАГЛУШКИ ДЛЯ ТЕКСТОВ ПРОГРАММЫ</ins>

##### Файл lab7.dpr

       program lab7;
       {$APPTYPE CONSOLE}
       uses
           SysUtils;
       {$L PPSTART.OBJ}
       PROCEDURE START; EXTERNAL;
       {$L COUNT .OBJ}
       FUNCTION COUNT:LONGWORD ; EXTERNAL;

       begin
       ASM
         CALL START
       END;
       end.

##### Файл PPSTART.ASM
       .386
       .model FLAT,PASCAL
       PUBLIC START
       extern A_B:near, SetCler:near, COUNT:near

       .DATA
       S 	DD 0,0,0,0
       S1 	DD 00001111000011110000111100001111B,1010101B 
                ;0-38 - РАЗРЯДЫ СТРОКИ
       S2 	DD 00111100001111000011110000111100B,1000001B 
                ;0-38 - РАЗРЯДЫ СТРОКИ
       L        DD 39;= ДЛИНА СТРОКИ


       .CODE
       START:
          PUSH OFFSET S1
          PUSH L
          CALL COUNT

          RET;
          END

##### Файл COUNT.ASM

         ;Составить подпрограмму с именем Count типа
         ;      function (const S: LONGWORD; L:LONGWORD)
         ;возвращающую число единиц битовой строки S длины L.
         .386
         .model FLAT,PASCAL
         PUBLIC COUNT

         .CODE
         COUNT:
         A EQU DWORD PTR[EBP+12]
         L EQU DWORD PTR[EBP+8]
         PUSH EBP
         MOV EBP,ESP


         RET 8
         END

##### Файл SetCler.asm

        ;Составить подпрограмму с именем Set1 типа
        ;   Procedure (var A: LONGWORD; N:LONGWORD; P:LONGWORD)
        ;выполняющую установку разряда N битовой строки S 
        ;в ноль, если P=0, в единицу,если P не равен 0.
        .386
        .model FLAT,PASCAL
        PUBLIC SetCler 

        .CODE
        SetCler PROC
        A EQU DWORD PTR[EBP+16]
        N EQU DWORD PTR[EBP+12]
        P EQU DWORD PTR[EBP+8]
        PUSH EBP
        MOV EBP,ESP

        RET 12
        SetCler ENDP
        END

##### Файл A-B.ASM

       ;Составить подпрограмму с именем A_B типа
       ;   Procedure (var A: LONGWORD; const B:LONGWORD; L:LONGWORD)
       ;выполняющую вычитание битовых строк A:=A \ B длины L. 
       .386
       .model FLAT,PASCAL
       PUBLIC A_B

       .CODE
       A_B PROC
       ;П\П ВЫЧИТАНИЯ БИТОВЫХ СТРОК 
       ;A И B ДЛИНЫ L
       A EQU DWORD PTR[EBP+16]
       B EQU DWORD PTR[EBP+12]
       LXY EQU DWORD PTR[EBP+8]
       PUSH EBP
       MOV EBP,ESP

       RET 12
       END