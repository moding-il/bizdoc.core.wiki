BizDoc implement Moment -like pipes based on DayJs.

Import [DayJs]() in project app.module.ts to manipulate date and time in TypeScript code.

```ts
import dayjs from 'dayjs';

dayjs().isBefore(date1);
```

> Use DayJs extensions to add functionalities.

#### TimeAgo Pipe

```html
{{ orderDate | amTimeAgo }}
```

#### Duration Pipe

```html
{{ number | amDuration : 'm' }}
```

#### DateFormat Pipe

#### Calendar Pipe

```html
{{ date | amCalendar }}
```

#### DurationFormat Pipe

```html
{{ number | amDuration : 'm' }}
```

#### Difference Pipe

Returns dates diff.

```html
{{ date1 | amDifference : date2 : 'd' }}
```

Returns days between date1 and date2.
