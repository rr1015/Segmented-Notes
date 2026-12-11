---
cssclasses:
---



> [!multi-column]
>
> >[!scroller] 
> > <div style="text-align: center;"> <p style="font-family: Keiko Script, sans-serif;">SESSIONS 🕕</p> </div>
> > 
> > ```dataviewjs
> > const pages = dv.pages()
> > const table = dv.markdownTable(['Pomodoro','Duration', 'Begin', 'End'],
> >     pages.file.lists
> >     .filter(item => item.pomodoro)
> >     .sort(item => item.end, 'desc')
> >     .map(item => {
> >         return [item.pomodoro, `${item.duration.as('minutes')} m`, item.begin, item.end]
> >     })
> >     .slice(0, 5) // Limit to 10 results
> > )
> > dv.paragraph(table)
> > ```
> > 
>
> > [!scroller] 
> > 
> > <div style="text-align: center;"> <p style="font-family: Keiko Script, sans-serif;">DAILY 📅</p> </div>
> > .
> > 
> > ```dataviewjs
> > const pages = dv.pages();
> > const emoji = "🍅";
> > dv.table(
> > ["Date", "Pomodoros", "Total"],
> > pages.file.lists
> >  .filter((item) => item?.pomodoro == "WORK")
> >  .groupBy((item) => {
> >    if (item.end && item.end.length >= 10) {
> > 	 return item.end.substring(0, 10);
> >    } else {
> > 	 return "Unknown Date";
> >    }
> >  })
> >  .map((group) => {
> >    let sum = 0;
> >    group.rows.forEach((row) => (sum += row.duration.as("minutes")));
> >    return [
> > 	 group.key,
> > 	 group.rows.length > 5
> > 	   ? `${emoji}  ${group.rows.length}`
> > 	   : `${emoji.repeat(group.rows.length)}`,
> > 	 `${sum} min`,
> >    ];
> >  })
> > )
> > ``` 


- 🍅(pomodoro::WORK) (duration:: 1m) (begin:: 2023-12-23 09:34) - (end:: 2023-12-23 09:35)
<!--ID: 1708787745579-->

- 🍅(pomodoro::WORK) (duration:: 1m) (begin:: 2023-12-23 09:36) - (end:: 2023-12-23 09:37)
<!--ID: 1708787745583-->

- 🍅(pomodoro::WORK) (duration:: 1m) (begin:: 2023-12-23 09:38) - (end:: 2023-12-23 09:39)
<!--ID: 1708787745588-->

- 🍅(pomodoro::WORK) (duration:: 1m) (begin:: 2023-12-23 09:39) - (end:: 2023-12-23 09:40)
<!--ID: 1708787745593-->

- 🥤(pomodoro::BREAK) (duration:: 1m) (begin:: 2023-12-23 09:40) - (end:: 2023-12-23 09:41)
<!--ID: 1708787745597-->

- 🍅(pomodoro::WORK) (duration:: 1m) (begin:: 2023-12-23 09:41) - (end:: 2023-12-23 09:42)
<!--ID: 1708787745601-->

- 🥤(pomodoro::BREAK) (duration:: 1m) (begin:: 2023-12-23 09:42) - (end:: 2023-12-23 09:43)
<!--ID: 1708787745608-->

- 🍅(pomodoro::WORK) (duration:: 1m) (begin:: 2023-12-23 09:43) - (end:: 2023-12-23 09:44)
<!--ID: 1708787745612-->

- 🥤(pomodoro::BREAK) (duration:: 1m) (begin:: 2023-12-23 09:44) - (end:: 2023-12-23 09:45)
<!--ID: 1708787745616-->

- 🍅(pomodoro::WORK) (duration:: 1m) (begin:: 2023-12-23 09:45) - (end:: 2023-12-23 09:46)
<!--ID: 1708787745620-->

- 🥤(pomodoro::BREAK) (duration:: 1m) (begin:: 2023-12-23 09:46) - (end:: 2023-12-23 09:47)
<!--ID: 1708787745626-->

- 🍅(pomodoro::WORK) (duration:: 1m) (begin:: 2023-12-23 09:47) - (end:: 2023-12-23 09:48)
<!--ID: 1708787745630-->

- 🥤(pomodoro::BREAK) (duration:: 1m) (begin:: 2023-12-23 09:48) - (end:: 2023-12-23 09:49)
<!--ID: 1708787745635-->

- 🍅(pomodoro::WORK) (duration:: 1m) (begin:: 2023-12-23 09:49) - (end:: 2023-12-23 09:50)
<!--ID: 1708787745641-->

- 🥤(pomodoro::BREAK) (duration:: 1m) (begin:: 2023-12-23 09:50) - (end:: 2023-12-23 09:51)
<!--ID: 1708787745650-->

- 🍅(pomodoro::WORK) (duration:: 1m) (begin:: 2023-12-23 09:51) - (end:: 2023-12-23 09:52)
<!--ID: 1708787745656-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-23 10:42) - (end:: 2023-12-23 12:30)
<!--ID: 1708787745661-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-23 12:30) - (end:: 2023-12-23 12:40)
<!--ID: 1708787745665-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-23 12:40) - (end:: 2023-12-23 15:24)
<!--ID: 1708787745669-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-23 15:24) - (end:: 2023-12-23 15:34)
<!--ID: 1708787745674-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-23 15:34) - (end:: 2023-12-23 16:34)
<!--ID: 1708787745679-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-23 16:34) - (end:: 2023-12-23 16:44)
<!--ID: 1708787745683-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-23 16:44) - (end:: 2023-12-24 17:58)
<!--ID: 1708787745687-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-27 16:39) - (end:: 2023-12-27 20:25)
<!--ID: 1708787745692-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-27 20:25) - (end:: 2023-12-27 20:35)
<!--ID: 1708787745697-->




- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-28 13:10) - (end:: 2023-12-28 14:10)
<!--ID: 1708787745701-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-28 14:10) - (end:: 2023-12-28 14:20)
<!--ID: 1708787745706-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-28 14:20) - (end:: 2023-12-28 15:20)
<!--ID: 1708787745711-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-28 15:20) - (end:: 2023-12-28 15:30)
<!--ID: 1708787745715-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-28 15:30) - (end:: 2023-12-28 16:30)
<!--ID: 1708787745719-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-28 16:30) - (end:: 2023-12-28 16:40)
<!--ID: 1708787745725-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-28 16:40) - (end:: 2023-12-28 18:35)
<!--ID: 1708787745729-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-28 18:35) - (end:: 2023-12-28 18:45)
<!--ID: 1708787745733-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-29 11:39) - (end:: 2023-12-29 12:39)
<!--ID: 1708787745739-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-29 12:39) - (end:: 2023-12-29 12:49)
<!--ID: 1708787745744-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-29 12:49) - (end:: 2023-12-29 14:54)
<!--ID: 1708787745748-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-29 14:54) - (end:: 2023-12-29 15:04)
<!--ID: 1708787745753-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-29 15:04) - (end:: 2023-12-29 16:04)
<!--ID: 1708787745758-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-29 16:04) - (end:: 2023-12-29 16:14)
<!--ID: 1708787745762-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-29 16:14) - (end:: 2023-12-29 17:14)
<!--ID: 1708787745767-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-29 17:14) - (end:: 2023-12-29 17:24)
<!--ID: 1708787745772-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-29 17:24) - (end:: 2023-12-29 18:24)
<!--ID: 1708787745777-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-29 18:24) - (end:: 2023-12-29 18:34)
<!--ID: 1708787745781-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-30 17:09) - (end:: 2023-12-30 18:09)
<!--ID: 1708787745785-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-30 18:09) - (end:: 2023-12-30 18:19)
<!--ID: 1708787745791-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-30 18:19) - (end:: 2023-12-30 20:18)
<!--ID: 1708787745796-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-30 20:18) - (end:: 2023-12-30 20:28)
<!--ID: 1708787745800-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-31 14:57) - (end:: 2023-12-31 15:57)
<!--ID: 1708787745805-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2023-12-31 15:57) - (end:: 2023-12-31 16:07)
<!--ID: 1708787745810-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2023-12-31 16:07) - (end:: 2023-12-31 17:40)
<!--ID: 1708787745815-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2024-01-02 12:52) - (end:: 2024-01-02 13:52)
<!--ID: 1708787745819-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2024-01-02 13:52) - (end:: 2024-01-02 14:13)
<!--ID: 1708787745824-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2024-01-02 14:57) - (end:: 2024-01-02 15:57)
<!--ID: 1708787745829-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2024-01-02 15:57) - (end:: 2024-01-02 16:07)
<!--ID: 1708787745833-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2024-01-02 16:07) - (end:: 2024-01-02 17:07)
<!--ID: 1708787745838-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2024-01-02 17:29) - (end:: 2024-01-02 18:50)
<!--ID: 1708787745843-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2024-01-02 18:51) - (end:: 2024-01-02 19:51)
<!--ID: 1708787745848-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2024-01-02 19:51) - (end:: 2024-01-02 20:01)
<!--ID: 1708787745852-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2024-01-03 12:50) - (end:: 2024-01-03 13:50)
<!--ID: 1708787745858-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2024-01-03 14:07) - (end:: 2024-01-03 15:21)
<!--ID: 1708787745863-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2024-01-03 15:21) - (end:: 2024-01-03 15:31)
<!--ID: 1708787745867-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2024-01-03 15:31) - (end:: 2024-01-03 17:16)
<!--ID: 1708787745873-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2024-01-03 19:26) - (end:: 2024-01-03 20:49)
<!--ID: 1708787745878-->

- 🍅(pomodoro::WORK) (duration:: 30m) (begin:: 2024-01-03 21:24) - (end:: 2024-01-03 21:54)
<!--ID: 1708787745882-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2024-01-04 14:30) - (end:: 2024-01-04 15:30)
<!--ID: 1708787745886-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2024-01-04 16:15) - (end:: 2024-01-04 17:15)
<!--ID: 1708787745891-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2024-01-04 17:15) - (end:: 2024-01-04 17:25)
<!--ID: 1708787745896-->

- 🍅(pomodoro::WORK) (duration:: 60m) (begin:: 2024-01-04 17:25) - (end:: 2024-01-04 18:25)
<!--ID: 1708787745900-->

- 🥤(pomodoro::BREAK) (duration:: 10m) (begin:: 2024-01-04 18:25) - (end:: 2024-01-04 18:35)
<!--ID: 1708787745904-->
