# TRACERT

***
## 1. Какво представлява?
 В Windows операционните системи командата е **tracert**, а за Linux/Unix операционните системи е **traceroute**. Това което прави командата е да проследи пътят който един пакет преминава от изтоника (клиентският компютър) до адреса на сървъра. По аналогия на командата ping командата tracert може да се използва както с IP адрес така и с домейн името на сървъра. Форматът на командата е
           tracert **IP/domain**.

## 2. Параметри и сравнителна таблица за всяка ОС
`<table>
<thead>
<tr>
<th>Параметър</th>
<th>Описание</th>
<th>Windows</th>
<th>macOS</th>
<th>Linux</th>
</tr>
</thead>
<tbody>
<tr>
<td>-d</td>
<td>Да не показва хост имената за адресите</td>
<td>Да</td>
<td>Не</td>
<td>Не</td>
</tr>
<tr>
<td>-d &#8211;debug</td>
<td>Linux debugging включено</td>
<td>Не</td>
<td>Не</td>
<td>Да</td>
</tr>
<tr>
<td>-h aximum_hops</td>
<td>Установяване на максималния брой хопове на заявките</td>
<td>Не</td>
<td>Не</td>
<td>Да</td>
</tr>
<tr>
<td>-m max_ttl</td>
<td>Максимален брой хопове</td>
<td>Не</td>
<td>Да</td>
<td>Да</td>
</tr>
<tr>
<td>-w timeout</td>
<td>Максимално време в милисекунди за всяка заявка</td>
<td>Да</td>
<td>Да</td>
<td>Не</td>
</tr>
<tr>
<td>-w waittime &#8211;wait=waittime</td>
<td>Максимално време в милисекунди за всяка заявка</td>
<td>Не</td>
<td>Не</td>
<td>Да</td>
</tr>
<tr>
<td>-I –icmp</td>
<td>Да използва ICMP echo за командата</td>
<td>Не</td>
<td>Не</td>
<td>Да</td>
</tr>
<tr>
<td>-R</td>
<td>Проверка на обратния път на заявката. Работи само с IPv6</td>
<td>Да</td>
<td>Не</td>
<td>Не</td>
</tr>
<tr>
<td>-S srcaddr</td>
<td>Адрес на източник, работи само с IPv6</td>
<td>Да</td>
<td>Не</td>
<td>Не</td>
</tr>
<tr>
<td>-4</td>
<td>Само IPv4</td>
<td>Да</td>
<td>Да</td>
<td>Да</td>
</tr>
<tr>
<td>-6</td>
<td>Само IPv6</td>
<td>Да</td>
<td>Да</td>
<td>Да</td>
</tr>
<tr>
<td>-p port</td>
<td>Избери порт за пробите</td>
<td>Не</td>
<td>Да</td>
<td>Не</td>
</tr>
<tr>
<td>-F</td>
<td>Не на фрагментацията</td>
<td>Не</td>
<td>Да</td>
<td>Да</td>
</tr>
<tr>
<td>-n</td>
<td>Да не се разрешава IP адресът</td>
<td>Не</td>
<td>Да</td>
<td>Да</td>
</tr>
</tbody>
</table>`

## 3.Синтаксис
* ###  Windows tracert синтаксис
**tracert [-d] [-h maximum_hops] [-j host-list] [-w timeout] [-R] [-S srcaddr] [-4] [-6] target_name**

![tracert](https://cyber-security.bg/wp-content/uploads/2020/08/windows-command-tracert.png)

* ###  macOS traceroute синтаксис
**traceroute [options] host [packetsize]**

* ###  Linux traceroute синтаксис
**traceroute [options] host_Address [pathlength]**