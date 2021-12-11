BizDoc uses MomentJs pipes.

Import [DayJs]() in project app.module.ts to manipulate date and time in TypeScript code.

```ts
import dayjs from 'dayjs';

dayjs().isBefore(date1);
```

> Use DayJs extensions to add functions.

#### TimeAgo Pipe

```html
{{ orderDate | amTimeAgo }}
```

#### Duration Pipe

#### DateFormat Pipe

#### Calendar Pipe

#### DurationFormat Pipe

#### Difference Pipe

Returns dates diff.

```html
{{ date1 | amDifference : date2 : 'd' }}
```

Returns days between dat1 and date2.
