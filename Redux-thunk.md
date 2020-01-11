Допустимо, нам потрібно реалізувати редакс стор який буде давати можливість завантажувати продукти з апі, і селектити/деселектити продукт в списку (чекбоксом, наприклад).
Канонічний вигляд такого стору з використанням redux-thunk для асинхронних екшинів буде мати приблизно такий вигляд:

```javascript
// redux/products/actionTypes.js
export const PRODUCT_LIST_FETCH_START = 'PRODUCT_LIST_FETCH_START';
export const PRODUCT_LIST_FETCH_SUCCESS = 'PRODUCT_LIST_FETCH_SUCCESS';
export const PRODUCT_LIST_FETCH_FAIL = 'PRODUCT_LIST_FETCH_FAIL';
export const PRODUCT_LIST_SELECT = 'PRODUCT_LIST_SELECT';
export const PRODUCT_LIST_UNSELECT = 'PRODUCT_LIST_UNSELECT';

// redux/products/actions.js
import {
  PRODUCT_LIST_FETCH_START,
  PRODUCT_LIST_FETCH_SUCCESS,
  PRODUCT_LIST_FETCH_FAIL,
  PRODUCT_LIST_SELECT,
  PRODUCT_LIST_UNSELECT,
} from './actionTypes';
import { api } from 'services';

function fetchProductsStart(query) {
  return {
    type: PRODUCT_LIST_FETCH_START,
    payload: query, // FSA compilant
  };
}

function fetchProductsSuccess(data) {
  return {
    type: PRODUCT_LIST_FETCH_SUCCESS,
    payload: data,
  };
}

function fetchProductsFail(error) {
  return {
    type: PRODUCT_LIST_FETCH_FAIL,
    payload: error,
  };
}

export function fetchProducts(query) { // thunk action creator
  return function (dispatch) {
    dispatch(fetchProductsStart(query))
    return api.fetchProducts(query).then(
      data => dispatch(fetchProductsSuccess(data)),
      error => dispatch(fetchProductsFail(error))
    );
  };
}

export function selectProduct(product) {
  return {
    type: PRODUCT_LIST_SELECT,
    payload: product,
  };
}

export function unSelectProduct(product) {
  return {
    type: PRODUCT_LIST_UNSELECT,
    payload: product,
  };
}

// redux/products/reducer.js
import {
  PRODUCT_LIST_FETCH_START,
  PRODUCT_LIST_FETCH_SUCCESS,
  PRODUCT_LIST_FETCH_FAIL,
  PRODUCT_LIST_SELECT,
  PRODUCT_LIST_UNSELECT,
} from './actionTypes';

const initialState = {
  data: null,
  fetching: false,
  fetchError: null,
  selectedItems: []
};

function todoApp(state = initialState, action) {
  switch (action.type) {
    case PRODUCT_LIST_FETCH_START:
      return {
        ...state,
        data: null,
        fetching: true,
        fetchError: null,
        selectedItems: [],
      };
    case PRODUCT_LIST_FETCH_SUCCESS:
      return {
        ...state,
        data: action.payload,
        fetching: false,
      };
    case PRODUCT_LIST_FETCH_SUCCESS:
      return {
        ...state,
        fetchError: action.payload,
        fetching: false,
      };
    case PRODUCT_LIST_SELECT:
      return {
        ...state,
        selectedItems: [...state.selectedItems, action.payload]
      };
    case PRODUCT_LIST_UNSELECT:
      return {
        ...state,
        selectedItems: state.selectedItems.filter(i => i !== action.payload),
      };
    default:
      return state
  }
}
```

Не зважаючи на дуже простий функціонал, виходить досить багато тексту. Його не дуже зручно читати, бо за тими всіма конструкціями губиться реальний смисл і логіка. Враховуючи, що в реальних проектах логіка складніша, і таких сторів буде багато - скоріш за все вся ця гора тексту буде писатися копіпастом/редагуванням існуючого коду. А тому будуть помилки і баги які потім не так легко продебажити.
Перше що можна зробити - використати redux-actions (https://redux-actions.js.org/introduction/motivation), щоб позбутися оголошення/імпорту констант для екшинів і перважно однотипного (оскільки в нас екшини FSA-complant) коду самих екшинів.

В redux-actions є функція createAction, яка робить приблизно наступне:

```javascript
createAction(type, payloadCreator = x => x) {
  const actionCreator = (...args) => {
    const payload = payloadCreator(...args);
    return { type, payload };
  };
  actionCreator.toString = () => type;
  return actionCreator;
}
```
з нею можна переписати стор наступним чином:

```javascript
// redux/products/actions.js
import { createAction } from ‘redux-actions’;
import { api } from ‘services’;

export const fetchProductsStart = createAction(‘PRODUCT_LIST_FETCH_START’);
export const fetchProductsSuccess = createAction(‘PRODUCT_LIST_FETCH_SUCCESS’);
export const fetchProductsFail = createAction(‘PRODUCT_LIST_FETCH_FAIL’);

export function fetchProducts(query) { // thunk action creator
  return function (dispatch) {
    dispatch(fetchProductsStart(query))
    return api.fetchProducts(query).then(
      data => dispatch(fetchProductsSuccess(data)),
      error => dispatch(fetchProductsFail(error))
    );
  };
}

export const selectProduct = createAction(‘PRODUCT_LIST_SELECT’);
export const unselectProduct = createAction(‘PRODUCT_LIST_UNSELECT’);

// redux/products/reducer.js
import {
  fetchProductsStart,
  fetchProductsSuccess,
  fetchProductsFail,
  selectProduct,
  unselectProduct,
} from ‘./actionTypes’;

const initialState = {
  data: null,
  fetching: false,
  fetchError: null,
  selectedItems: []
};

export function reducer(state = initialState, action) {
  switch (action.type) {
    case fetchProductsStart.toString():
      return {
        ...state,
        data: null,
        fetching: true,
        fetchError: null,
        selectedItems: [],
      };
    case fetchProductsSuccess.toString():
      return {
        ...state,
        data: action.payload,
        fetching: false,
      };
    case fetchProductsFail.toString():
      return {
        ...state,
        fetchError: action.payload,
        fetching: false,
      };
    case selectProduct.toString():
      return {
        ...state,
        selectedItems: [...state.selectedItems, action.payload]
      };
    case unselectProduct.toString():
      return {
        ...state,
        selectedItems: state.selectedItems.filter(i => i !== action.payload),
      };
    default:
      return state
  }
}
```

Код функції fetchProducts також досить однотипний для всіх асинхронниї функцій: виконати екшин start тоді запустити асинхронну операцію, і за її результатами виконати екшин fail / success. Щоб не повторювати це для кожного асинхронного екшина, можна використати redux-thunk-actions (https://github.com/machadogj/redux-thunk-actions)
Тоді коду стане ще трохи менше:


```javascript
// redux/products/actions.js
import { createAction } from 'redux-actions';
import { createActionThunk } from 'redux-thunk-actions';
import { api } from 'services';

export const fetchProducts = createActionThunk(
  'PRODUCT_LIST_FETCH', 
  query => api.fetchProducts(query)
);
export const selectProduct = createAction('PRODUCT_LIST_SELECT');
export const unselectProduct = createAction('PRODUCT_LIST_UNSELECT');

// redux/products/reducer.js
import { fetchProducts, selectProduct, unselectProduct } from './actions';

const initialState = {
  data: null,
  fetching: false,
  fetchError: null,
  selectedItems: []
};

export default function reducer(state = initialState, action) {
  switch (action.type) {
    case fetchProducts.START:
      return {
        ...state,
        data: null,
        fetching: true,
        fetchError: null,
        selectedItems: [],
      };
    case fetchProducts.SUCCESS:
      return {
        ...state,
        data: action.payload,
        fetching: false,
      };
    case fetchProducts.FAIL:
      return {
        ...state,
        fetchError: action.payload,
        fetching: false,
      };
    case selectProduct.toString():
      return {
        ...state,
        selectedItems: [...state.selectedItems, action.payload]
      };
    case unselectProduct.toString():
      return {
        ...state,
        selectedItems: state.selectedItems.filter(i => i !== action.payload),
      };
    default:
      return state
  }
}
```

Тепер можна трохи апгрейднути редюсери. Для початку можна замінити switch/case на об‘єкт.


```javascript
// redux/products/reducer.js
import { fetchProducts, selectProduct, unselectProduct } from './actions';

const initialState = {
  data: null,
  fetching: false,
  fetchError: null,
  selectedItems: []
};

const actionsMap = {
  [fetchProducts.START]: (state, action) => ({
     ...state,
     data: null,
     fetching: true,
     fetchError: null,
     selectedItems: [],
  }),
  [fetchProducts.SUCCESS]: (state, action) => ({
     ...state,
     data: action.payload,
     fetching: false,
  }),
  [fetchProducts.FAIL]: (state, action) => ({
     ...state,
     fetchError: action.payload,
     fetching: false,
  }),
  [selectProduct]: (state, action) => ({
     ...state,
     selectedItems: [...state.selectedItems, action.payload],
  }),
  [unselectProduct]: (state, action) => ({
     ...state,
     selectedItems: state.selectedItems.filter(i => i !== action.payload),
  }),
};

export default function reducer(state = initialState, action) {
  const actionReducer = actionsMap[action.type];
  return actionReducer ? actionReducer(state, action) : state;
}
```



Кожне поле об‘єкту є по суті маленьким редюсекром для якогось окремого екшина. Заміна світча об‘єктом інколи дає більш компактний і читабельний код, і при великій кількості варіантів світча навіть працює швидше (я перевіряв, при n > 5 уже краща швидкодія ніж switch).

Тут все ще багато повторюваного коду - кожна функція робить копію стейту через спред оператор, і оверрайдить там поля які потрібно змінити. Код який це робить можна винести за рамки цих функцій, а з самих функції повертати не весь стейт, а тільки дельту (по аналогії із setState в реакт компонентах - там ми не встановлюємо весь стейт, а тільки дельту, очікуючи що насправді за кулісами створиться нова копія стайту з відповідними змінами. Тому можна очікувати що такі функції в редюсері будуть інтуїтивно зрозумілі тим хто працює з реактом). Такий підхід матиме 2 переваги:
- ще компактніший код
- дозволяє уникнути помилки, коли замість створення копії стейту вносяться зміни в існуючий стейт. Тут копіювання стейту відбувається за кулісами і безумовно

```javascript
// redux/products/reducer.js
import { fetchProducts, selectProduct, unselectProduct } from ‘./actions’;

const initialState = {
  data: null,
  fetching: false,
  fetchError: null,
  selectedItems: []
};

const actionsMap = {
  [fetchProducts.START]: (state, action) => ({
     data: null,
     fetching: true,
     fetchError: null,
     selectedItems: [],
  }),
  [fetchProducts.SUCCESS]: (state, action) => ({
     data: action.payload,
     fetching: false,
  }),
  [fetchProducts.FAIL]: (state, action) => ({
     fetchError: action.payload,
     fetching: false,
  }),
  [selectProduct]: (state, action) => ({
     selectedItems: [...state.selectedItems, action.payload],
  }),
  [unselectProduct]: (state, action) => ({
     selectedItems: state.selectedItems.filter(i => i !== action.payload),
  }),
};

export default function reducer(state = initialState, action) {
  const actionReducer = actionsMap[action.type];
  return actionReducer
    ? { ...state, ...actionReducer(state, action) }
    : state;
}
```

Оскільки параметр action використовується частіше ніж state, ми можемо поміняти їх місцями - action поставити на пере місце. Крім того, оскільки в самому екшині нас тепер цікавить лише payload (бо type ми вже дивились на етапі видору ф-ції) то можемо передавати тільки його. Ну і сам код який вміє ось так працювати з actionsMap, виносимо в окремий файл (в нас це src/redux/createReducer.js )

тоді повний код нашого редакс стору буде виглядати наступним чином:


```javascript
// redux/products/actions.js
import { createAction } from 'redux-actions';
import { createActionThunk } from 'redux-thunk-actions';
import { api } from 'services';

export const fetchProducts = createActionThunk(
  'PRODUCT_LIST_FETCH', 
  query => api.fetchProducts(query)
);
export const selectProduct = createAction('PRODUCT_LIST_SELECT');
export const unselectProduct = createAction('PRODUCT_LIST_UNSELECT');

// redux/products/reducer.js
import { fetchProducts, selectProduct, unselectProduct } from './actions';
import { createReducer } from './createReducer';

const initialState = {
  data: null,
  fetching: false,
  fetchError: null,
  selectedItems: []
};

export default createReducer(initialState, {
  [fetchProducts.START]: () => ({
     data: null,
     fetching: true,
     fetchError: null,
     selectedItems: [],
  }),
  [fetchProducts.SUCCESS]: data => ({ data, fetching: false }),
  [fetchProducts.FAIL]: fetchError => ({ fetchError, fetching: false }),

  [selectProduct]: (item, { selectedItems }) => ({
     selectedItems: [...selectedItems, item],
  }),
  [unselectProduct]: (item, { selectedItems }) => ({
     selectedItems: selectedItems.filter(i => i !== item),
  }),
});
```

В результаті отримуємо значно компакніший, декларативний код для редакс сторів, з меншим рівнем шуму/корисної інформації.
Крім того в нас з’являється можливість перевикористовувати і розширювати логіку як для екшинів , так і для редюсерів