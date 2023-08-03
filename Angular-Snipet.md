### Commands
``` Oh-My-Zsh
# git
# new a branch base on develop branch
git reset --hard && git switch $(git_develop_branch) && git pull && npm install -f && git checkout new_branch_path
grhh && gswd && gl && npmF && gcb x

# new a branch base on develop branch
git reset --hard && git reset --hard original\x && npm install -f && git checkout new_branch_path
gghh && groh branch_name && npmF && gcb x

git push origin $(current_branch)
ggp

git rebase $(git_develop_branch)
grbd

# library build command 
npm run packagr && cd dist && npm pack && cd ..
npm publish ./dist

# skip share analytics
NG_CLI_ANALYTICS=ci && npmst

# lagacy run
NODE_OPTIONS=--openssl-legacy-provider npmst
```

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
  ### Ag Grid
``` HTML5
<ag-grid-angular
    style="width: 100%; height: calc(100vh - 200px);" 
    class="{{theme}}"  
    [rowData]="rowData" 
    [columnDefs]="columnDefs"
    [gridOptions]="gridOptions"
    [overlayLoadingTemplate]="overlayLoadingTemplate" 
    [overlayNoRowsTemplate]="overlayNoRowsTemplate" 
    [suppressMenuHide]="true"
    [processCellForClipboard]="processCellForClipboard"
    [unSortIcon]="true"
    [animateRows]="true"
    [enableRangeSelection]="true"
>
</ag-grid-angular>

overlayLoadingTemplate = '<span class="ag-overlay-loading-center">Loading...</span>';
overlayNoRowsTemplate = '<span class="ag-overlay-loading-center">No Rows to show</span>';

this.gridApi.setRowData( x.cachePages.length?x.cachePages[x.pageNumber - 1]:[]);
this.gridApi.hideOverlay();
```
#### gridOptions
``` TypeScript
this.gridOptions = {
        tooltipShowDelay: 100,
        enableBrowserTooltips: true,
        defaultColDef: {
          resizable: true,
          sortable: true,
          autoHeight: true,   // <-- & HERE  
          menuTabs: ['filterMenuTab', 'columnsMenuTab'],
        },
      };
```
#### Clipboard
``` TypeScript
 processCellForClipboard(params) {
    if (["string", "number"].includes(typeof params.value)) {
      return params.value;
    }else if(Array.isArray(params.value)){
      return params.value.map(x=>x.codeName).join("\n");
    }
    return params.value??"";
  }
```
#### columnDefs
``` TypeScript
{
    headerName: selectedSuggestGroupTab === "Key Activities" ? "Key Activity" : "Risks" === selectedSuggestGroupTab ? "Risk Statement" : 'Milestone Name',
    field: "name",
    wrapText: false,
    // cellRenderer: 'userEmailRenderer',
    // cellRendererParams:{
    //   title: 'email',
    //   key: 'displayName'
    // },
    tooltipValueGetter: params=>{
        let users = params.data.suggestions.reduce((a,b)=>({...a, [b.createdBy.email]: b.createdBy }),{});
        return Object.keys(users).sort((k1,k2)=>users[k2].displayName-users[k1].displayName).join(", ");
    },
    valueGetter: params =>{
      let users = params.data.suggestions.reduce((a,b)=>({...a, [b.createdBy.email]: b.createdBy }),{});
      return Object.keys(users).sort((k1,k2)=>users[k2].displayName-users[k1].displayName).map(x=>users[x].displayName).join(", ");
    },
    flex: 3,
    minWidth: 100,
    maxWidth: 350,
    cellStyle: { 'white-space': 'normal', "word-break": "break-word" },
    flex: selectedSuggestGroupTab === "Key Activities" ? 4 : 3,
    suppressKeyboardEvent: suppressKeyboardFunc.atag('a'),        
    cellRendererSelector: params => {
      // no renderer if suggestion is new milestone
      if (params.data.suggestions[0].metaData.parentType==='Milestone'&&params.data.suggestions[0].metaData.key==="dtoType") {
        return undefined;
      }
      return {
        component: 'linkRenderer',
        params:  {
          routerLink: [],
          queryParams: (p) => ({  [selectedSuggestGroupTab === "Key Activities" ? "keyActivityId" : "Risks" === selectedSuggestGroupTab ? "keyActivityId" : 'milestoneId']: 
          selectedSuggestGroupTab !== "Key Activities" ?p.data.kaId:p.data.parentId, tab: 'suggestions', subtab:'submitted'   }),
        }
      };
    },
},
```
#### Suppress Keyboard Event
``` Typescript

function suppressAtag(controlElementTag: 'select' | 'input' | 'textarea' | 'a' | 'button') {
  return params => {
    const event: KeyboardEvent = params.event;
    const eventEle = params.event.target;
    let gridCell = eventEle;
    while (gridCell.role !== 'gridcell') {
      gridCell = gridCell.parentElement;
    }
    const controlElement = gridCell.querySelector(controlElementTag);
    if (!controlElement || event.ctrlKey) {
      return false;
    }
    if (event.key === "Tab" && eventEle === gridCell) {
      controlElement.focus();
      // console.log(controlElement);
      event.preventDefault();
      event.stopPropagation();
      return true;
    }
    if(event.key==="Enter"&& eventEle === gridCell){
      controlElement.click();
      return true;
    }
    return false;
  };
}

function suppressAtags(controlElementTag: 'select' | 'input' | 'textarea' | 'a' | 'button', parentNodeName: string) {
  return params => {
    const event: KeyboardEvent = params.event;
    const eventEle = params.event.target;
    const eventEleIsAtag = eventEle.nodeName == controlElementTag.toUpperCase();
    let gridCell = eventEle;
    while (gridCell.role !== 'gridcell') {
      gridCell = gridCell.parentElement;
    }
    let atagArray = [];
    if (!eventEleIsAtag) {
      atagArray = eventEle.querySelectorAll(controlElementTag);
    } else {
      let parentTag = eventEle.parentElement;
      while (parentTag.nodeName != parentNodeName.toUpperCase()) {
        parentTag = parentTag.parentElement;
      }
      atagArray = parentTag.querySelectorAll(controlElementTag);
    }
    if (params.event.ctrlKey || atagArray.length === 0) {
      return false;
    }
    if (params.event.key === "Tab") {
      if (eventEle === gridCell) {
        if (event.shiftKey) {
          atagArray[atagArray.length - 1].focus();
        } else {
          atagArray[0].focus();
        }
      }
      if (eventEleIsAtag) {
        let index = Array.prototype.indexOf.call(atagArray, eventEle);
        if (event.shiftKey) {
          if (index < 1) {
            return false;
          } else {
            atagArray[index - 1].focus();
          }
        } else {
          if (index + 1 === atagArray.length) {
            return false;
          } else {
            atagArray[index + 1].focus();
          }
        }
      }
      event.stopPropagation();
      event.preventDefault();
      return true;
    }
    return false;
  }
}
```
