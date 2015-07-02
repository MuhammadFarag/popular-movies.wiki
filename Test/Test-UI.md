# Testing UI components

### Resources

### Test a UI component is present
- Testing UI Components: https://developer.android.com/training/activity-testing/activity-ui-testing.html
```java
public void testUIShouldHaveGridView() {
    final View decorView = getActivity().getWindow().getDecorView();
    GridView gridViewLayout = (GridView) getActivity().findViewById(R.id.grid_view_layout);
    ViewAsserts.assertOnScreen(decorView, gridViewLayout);

    final ViewGroup.LayoutParams layoutParams =
            gridViewLayout.getLayoutParams();
    assertNotNull(layoutParams);
    assertEquals("Layout width", layoutParams.width, WindowManager.LayoutParams.MATCH_PARENT);
    assertEquals("Layout height", layoutParams.height, WindowManager.LayoutParams.MATCH_PARENT);
}
```
I have noticed though that if a UI component is not in the UI, yet. For an example, it is intended to add this component programmatically at a later stage, A null will be returned when attempting to find this view by id. Thus, a call for `ViewAsserts.assertOnScreen(decorView, gridViewLayout)` will yield *NullPointerException* if the *gridViewLayout* is not there. Thus, it might be necessary to put and *assertNotNull* assertion prior to *assertOnScreen* call.

### Test ArrayAdapter
http://stackoverflow.com/questions/11541114/unittesting-of-arrayadapter