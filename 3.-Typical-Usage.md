In this section, I will show you how to build a user card item like this:
![](https://github.com/boybeak/DelegateAdapter/blob/master/picture/jobs.jpg)
As usual, you must new a DelegateAdapter before using it.
If you already have a RecyclerView called **recyclerView**
```
DelegateAdapter adapter = new DelegateAdapter (context);
recyclerView.setAdapter (adapter);
```
Assume you have a model data class as below:
```
public class User {
    public int id;
    public String name;
    public String profile;
    public String bio;
}
```
This class should implements LayoutImpl or DelegateImpl. But defining a delegate class is better, because this can avoid behavior conflict between data itself and UI logic.
Define a delegate call **UserDelegate**:
```
public class UserDelegate extends AbsDelegate<User, UserHolder> {
    
    public UserDelegate(User t) {
        super(t);
    }

    @Override
    public int getLayout() {
        return R.layout.layout_user;
    }

    @Override
    public Class<UserHolder> getHolderClass() {
        return UserHolder.class;
    }
}
```
Or extend **AnnotationDelegate**:
```
@DelegateInfo(layoutID = R.layout.layout_user, holderClass = UserHolder.class)
public class UserDelegate extends AnnotationDelegate<User, UserHolder> {

    public UserDelegate(User t) {
        super(t);
    }
}
```
But anyway, you need define a layout and UserHolder class first.

layout_user.xml
```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <android.support.v7.widget.AppCompatImageView
        android:id="@+id/profile"
        android:layout_width="40dp"
        android:layout_height="40dp"
        android:layout_margin="8dp"
        android:scaleType="centerCrop"/>
    <android.support.v7.widget.AppCompatTextView
        android:id="@+id/name"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textAppearance="@style/TextAppearance.AppCompat.Body1"
        android:textStyle="bold"
        android:layout_toEndOf="@+id/profile"
        android:layout_alignTop="@+id/profile"/>
    <android.support.v7.widget.AppCompatTextView
        android:id="@+id/bio"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textAppearance="@style/TextAppearance.AppCompat.Caption"
        android:textStyle="bold"
        android:layout_toEndOf="@+id/profile"
        android:layout_below="@+id/name"
        />
</RelativeLayout>
```
UserHolder.java
```
public class UserHolder extends AbsViewHolder<UserDelegate> {

    private AppCompatImageView profileIv;
    private AppCompatTextView nameTv, bioTv;

    public UserHolder(View itemView) {
        super(itemView);

        profileIv = findViewById(R.id.profile);
        nameTv = findViewById(R.id.name);
        bioTv = findViewById(R.id.bio);
    }

    @Override
    public void onBindView(Context context, UserDelegate t, int position, DelegateAdapter adapter) {
        User user = t.getSource();
        Glide.with(context).load(user.profile).into(profileIv);
        nameTv.setText(user.name);
        bioTv.setText(user.bio);
    }
}
```
As you already have UserDelegate and UserHolder, you can add data now.
```
User user = new User();
        user.id = 0;
        user.name = "Steve Jobs";
        user.profile = "http://www.deyoungmedia.com/wp-content/uploads/2014/07/steve-jobs-morreu-brasil-153927.jpg";
        user.bio = "Stay Hungry. Stay Foolish";
        mAdapter.add(new UserDelegate(user));
```

#### In summary
The Delegate tell DelegateAdapter which layout should use and which ViewHolder should bind.There no need to care about **getItemType** method any more. You can just add other types of data directly and ignore the **getItemType** method.