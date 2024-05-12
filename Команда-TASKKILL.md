# TASKKILL

***
## 1. Какво представлява?
Taskkill е команда за Windows Command Prompt (cmd), която прекратява една или повече задачи. Това е подобно на прекратяването на Task Manager на задачи, но от командния ред. Taskkill може също да извърши действия като принудително прекратяване на програма, ако тя не се затваря нормално, или да прекрати няколко програми едновременно.

## 2. Синтаксис

**taskkill [/s <computer> [/u [<domain>\]<username> [/p [<password>]]]] {[/fi <filter>] [...] [/pid <processID> | /im <imagename>]} [/f] [/t]**

## 3. Параметри

<table>
<thead>
<tr>
<th>Parameter</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>/s <code>&lt;computer&gt;</code></td>
<td>Указва името или IP адрес на отдалечен компютър (не използвайте обратни наклонени черти). По подразбиране е локалният компютър.</td>
</tr>
<tr>
<td>/u <code>&lt;domain&gt;\&lt;username&gt;</code></td>
<td>Изпълнява командата с разрешенията на потребителя, указан от <code>&lt;domain&gt;\&lt;username&gt;</code>. Параметърът /u може да бъде указан само ако е указан и /s. По подразбиране се използват разрешенията на потребителя, който в момента е влезнал в компютъра, от който се издава командата.
</td>
</tr>
<tr>
<td>/p <code>&lt;password&gt;</code></td>
<td>Задава паролата на потребителския акаунт, указан в параметъра /u.</td>
</tr>
<tr>
<td>/fi <code>&lt;filter&gt;</code></td>
<td>Прилага филтър, за да избере набор от задачи. Можете да използвате повече от един филтър или да използвате знака за маска (<code>*</code>), за да уточните всички задачи или имена на изображения.Валидните филтри са изброени в раздела  "Имена на филтри, оператори и стойности" на тази статия.</td>
</tr>
<tr>
<td>/pid <code>&lt;processID&gt;</code></td>
<td>Посочва идентификационния номер на процеса, който трябва да бъде прекратен.</td>
</tr>
<tr>
<td>/im <code>&lt;imagename&gt;</code></td>
<td>Посочва името на изображението на процеса, който трябва да бъде прекратен. Използвайте символа за шаблон (<code>*</code>), за да посочите всички имена на изображения.</td>
</tr>
<tr>
<td>/f</td>
<td>Указва, че процесите трябва да бъдат принудително прекратени. Този параметър се игнорира за отдалечени процеси; всички отдалечени процеси се прекратяват принудително.</td>
</tr>
<tr>
<td>/t</td>
<td>Прекратява определения процес и всички child процеси, стартирани от него.</td>
</tr>
</tbody>
</table>

## 4. Имена на филтри, оператори и стойности

<table>
<thead>
<tr>
<th>Име на филтър</th>
<th>Оператор</th>
<th>Стойност/и</th>
</tr>
</thead>
<tbody>
<tr>
<td>STATUS</td>
<td>eq, ne</td>
<td><code>RUNNING | NOT RESPONDING | UNKNOWN</code></td>
</tr>
<tr>
<td>IMAGENAME</td>
<td>eq, ne</td>
<td>Име на изображението</td>
</tr>
<tr>
<td>PID</td>
<td>eq, ne, gt, lt, ge, le</td>
<td>Стойността на PID</td>
</tr>
<tr>
<td>SESSION</td>
<td>eq, ne, gt, lt, ge, le</td>
<td>Номер на сесията</td>
</tr>
<tr>
<td>CPUtime</td>
<td>eq, ne, gt, lt, ge, le</td>
<td>CPU време във формат HH:MM:SS, където MM и SS са между 0 и 59 </td>
</tr>
<tr>
<td>MEMUSAGE</td>
<td>eq, ne, gt, lt, ge, le</td>
<td>Използване на паметта в KB</td>
</tr>
<tr>
<td>USERNAME</td>
<td>eq, ne</td>
<td>Всяко валидно потребителско име ( user или domain\user)
</td>
</tr>
<tr>
<td>SERVICES</td>
<td>eq, ne</td>
<td>Име на услугата</td>
</tr>
<tr>
<td>WINDOWTITLE</td>
<td>eq, ne</td>
<td>Заглавие на прозореца</td>
</tr>
<tr>
<td>MODULES</td>
<td>eq, ne</td>
<td>DLL име</td>
</tr>
</tbody>
</table>