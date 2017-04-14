A service which wrap toastr library

```typescript
declare const toastr: any;

@Injectable()
export class ToastrService {
  public success(message: string, title?: string) {
    toastr.success(message, title);
  }

  public info(message: string, title?: string) {
    toastr.info(message, title);
  }

  public warning(message: string, title?: string) {
    toastr.warning(message, title);
  }

  public error(message: string, title?: string) {
    toastr.error(message, title);
  }
}
```