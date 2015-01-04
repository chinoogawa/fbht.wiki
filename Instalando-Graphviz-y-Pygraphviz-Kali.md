<br>

Para los que tengan problemas en su Kali, cuando escogen la opción 14:
<br>

**14) Bypass friendship privacy with graph support**

<br>
<br>
**Error:**

____Traceback (most recent call last):____
  ____File "main.py", line 589, in <module>____
    ____main()____
  ____File "main.py", line 354, in main____
    ____simpleGraph(friendList, victim)____
  ____File "/root/Desktop/security/facebook_hacking_tool/fbht-master/mainFunc.py", line 1914, in simpleGraph____
    ____write_dot(myGraph,os.path.join(root,directory,victim+"graph_color.dot"))  ____
  ____File "/usr/local/lib/python2.7/dist-packages/networkx-1.9-py2.7.egg/networkx/drawing/nx_agraph.py", line 177, in write_dot____
    ____'(not available for Python3)')____
____ImportError: ('requires pygraphviz ', 'http://networkx.lanl.gov/pygraphviz ', '(not available for Python3)')____

<br>

**Solución**

<br>

Este error se genera por que falta instalar librerías para los gráficos (Dependencias)
<br><br>
Utilizen los siguientes comandos en su Kali para solucionar el incidente

* apt-get install graphviz graphviz-dev pkg-config

* easy_install pygraphviz