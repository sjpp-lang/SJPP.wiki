# base structure
    #install <extensionName>;
    universal Variable;
    sprite name(){
    …
    }

# main commands
Код:
В основе:
(Тип данных) var = значение
sprite название{
…
}
begin{
…
} - код который выполняется при запуске проекта
send(событие) - выполняет все в командах event
event(событие){
…
}
if(условие){
…
}
for(start,stop,step{
…
} - как for в c++/js
foreach(var,list){
…
} - как for в пацтоне (переменная задается в каждый элемент списка при итерации)
repeat(times){
…
} - как блок повторить из скретча
while(condition){
…
}