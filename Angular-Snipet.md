### 2 way binding
``` TypeScript
// @Input() size;
size;
@Input('size') set setSize(value){
  this.size = value;
}
@Output() sizeeChange = new EventEmitter();
```


### rxjs
``` TypeScript
private paginationBS = new BehaviorSubject({
    cacheStates: {},
    processedItems: {},
    pageNumber: 1
} as Partial<Pagination>); // initia state
paginationState$ = this.paginationBS.asObservable().pipe(
    // will not emit until cacheData get populated
    filter(x => Boolean(x.cacheData)),
    // emit new state if 2 consecutive state events/pageNumber/expectRecordsCount are different
    distinctUntilChanged((a, b) => ['event', 'pageNumber', 'expectRecordsCount'].every(x => a[x] === b[x])),
    // bufferSize: 1, emit 1 latest record for new subscribers. 
    // refCount: true, the unsubscribe is called on the source and the source would stop emitting, if no subscribers
    shareReplay({ refCount: true, bufferSize: 1 });
```
### Custom FormControl
``` TypeScript
@Component({
  selector: 'combobox-control',
  changeDetection: ChangeDetectionStrategy.OnPush,
  templateUrl: './combobox-control.html',
  host: {
    'class.slds-form-element': 'true',
  },
  providers: [ComboboxControlService,
    {
      provide: NG_VALUE_ACCESSOR,
      multi: true,
      useExisting: ComboboxControl
    },
  ]
})
export class ComboboxControl implements ControlValueAccessor, OnDestroy, AfterContentInit {
...
  writeValue(obj: any): void {
    this.selection = obj;
    this.updateDispaly();
  }
  registerOnChange(fn: any): void {
    this.onChange = fn;
  }
  onChange = (x) => { };
  onTouched = () => { };;
  validatorChange;
  registerOnTouched(fn: any): void {
    this.onTouched = fn;
  }
  touched = false;
  markAsTouched() {
    if (!this.touched) {
      this.onTouched();
      this.touched = true;
    }
  }
``` 
### child css 
``` TypeScript
import { ViewEncapsulation } from '@angular/core';

@Component({
    ....
    encapsulation: ViewEncapsulation.None
})
```
 