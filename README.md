# todo-list-python
A simple command-line To-Do List application built with Python.
print("-----To Do List------")
l1=["Wake up early","Have Banana shake","Go to College","Have lunch","Go to Gym","Sleep"]
while True:
    print("Select any one option from the following:\na)Add Task\nb)Remove Tasks\nc)Show Tasks\nd)Exit")
    choose=input("Type a,b,c,d for the following task:")
    sh=choose.lower()
    if(sh!="a" and sh!="b" and sh!="c" and sh!="d"):
        print("Type only a,b,c and d")
        break
    if(sh=="a"):
        add=input("Enter the task:")
        l1.append(add)
       
    elif(sh=="b"):
        rem=input("Type what you want to remove")
        if(rem in l1):
            l1.remove(rem)
        else:
            print("You cant remove an item which is not even present in the list")
         
    elif(sh=="c"):
        print(l1)
        
    else:
        break
