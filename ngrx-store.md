# Concepts
* Store
   * `Rx.Observable`
   * `Rx.Observer`
   * `Rx.BehaviorSubject = Rx.Observable + Rx.Observer` (composition, variant of `Rx.Subject`)
> dispatcher, reducer and state based on Rx.BehaviorSubject
* Reducer: similar as reducer in Redux. It is a pure function (type of `ActionReducer`)
* Action: similar as action in Redux. It is object composed of `type` and `payload` (optional)
# Usages
* Install ngrx/store
* Define Main Store Module
* Create Action creator, Action Reducer
* Connect Reducer to the Store
* Connect Reducer to the Component
## Install
```
npm install ngrx/store ngrx/core --save-dev
```
## Define Main Store
* Define app state
```typescript
export interface AppState {
}
```
* Define actions (creator)
```typescript
const actions = [
];
```
* Define reducers
```typescript
const reducers = { };
```
## Create Action creator, Action Reducer
### Action creator
* Decorate with `@Injectable()` to make action creators as service
* Each action creator method returns an Action object
```typescript
import { Injectable } from '@angular/core';
import { Action } from '@ngrx/store';
@Injectable()
export class YoutubeVideosActions {
  static ADD = '[YoutubeVideos] ADD_VIDEOS';
  static RESET = '[YoutubeVideos] RESET';
  addVideo(videos: GoogleApiYouTubeVideoResource[]): Action {
    return {
      type: YoutubeVideosActions.ADD,
      payload: videos
    };
  }
  reset(): Action {
    return {
      type: YoutubeVideosActions.RESET
    };
  }
}
```
### Action Reducer
* A function returns `ActionReducer<T>` : `T` is model class or interface
* State is **not mutate** directly, returns a new state.
```typescript
import { ActionReducer, Action } from '@ngrx/store';
import { YoutubeVideosActions } from './youtube-videos.actions';
export interface EchoesVideos {};
export function videos (state: EchoesVideos = [], action: Action): ActionReducer<EchoesVideos> {
  switch (action.type) {
    case YoutubeVideosActions.ADD:
      return [...state, ...action.payload];
    case YoutubeVideosActions.RESET:
      return [];
    default:
      return state;
  }
};
```
> NOTE: Unit test reducer?
## Connect Reducer to Store
```typescript
// Update app state, action creators, action reducers
export interface AppState {
  videos: EchoesVideos;
}
const actions = [
  YoutubeVideosActions
];
const reducers = { videos };

// Define Store Module
@NgModule({
  imports: [
    StoreModule.provideStore(reducers),
  ],
  declarations: [],
  exports: [],
  providers: [ ...actions ]
})
export class CoreStoreModule {};
```
## Connect Reducer to Component
* Inject action creator and store through component's constructor
   * `Store` imported from `'ngrx/store'`
```typescript
constructor(private youtubeVideosActions: YoutubeVideosActions,
            private store: Store<EchoesState>) {}
```
* Get state, `select` function of store returns an **observable**
```typescript
videos$ = this.store.select(state => state.videos);
```
* Use `async` pipe to transform the observable in template
```typescript
<div *ngFor="let playlist of playlists$ | async">
 {{ // ... }}
</div>
```
* Dispatch an action
```typescript
this.store.dispatch(this.youtubeVideosActions.addVideos(YoutubeMediaItemsMock));
```