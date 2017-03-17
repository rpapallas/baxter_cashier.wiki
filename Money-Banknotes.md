This section is about the banknotes that are used in the project. Banknotes are used between Baxter and the customer to establish a payment. This project works with defined banknotes (fake banknotes).

<table>
 <tr>
   <td>
    <img src="https://github.com/papallas/baxter_cashier/tree/master/documents/Banknotes/Banknotes%20(PNG)/five_bill.png" alt="Five Bill" width="200">
   </td>
   <td>
    <img src="https://github.com/papallas/baxter_cashier/tree/master/documents/Banknotes/Banknotes%20(PNG)/one_bill.png" alt="One Bill" width="200">
   </td>
 </tr>
</table>

Edit Templates
------------------
The money bills were created using the Pixelmator software. If you need to edit or create new notes the files are available under `documents/Money Bills/Templates (Editable)` directory.

The money recognition part works using AR tracking using [`ar_track_alvar`](http://wiki.ros.org/ar_track_alvar). Each banknote has assigned an AR code. The AR code attached to each banknote represents the number or amount the banknote worth, for One Banknote the number AR represents is the number 1 and for the five banknote the number 5. To generate those AR numbers is straightforward using the [`ar_track_alvar`](http://wiki.ros.org/ar_track_alvar) library:

```
rosrun ar_track_alvar createMarker Num
```

For example:
```
rosrun ar_track_alvar createMarker 5
```

This command will create an AR image that you can then use to attach it to the banknote you want to represent.

![Editing banknotes](https://cloud.githubusercontent.com/assets/6514550/24065366/406644a0-0b62-11e7-975a-cf6b13025a9f.png)

The above picture shows the editing process of the `template.pxm` file which will allow you to define your own banknote if you want to.

You need to edit four things:
1. Change the background colour of the banknote to give it a unique and distinguishable colour from the other existing banknotes. Edit the `Background Colour` layer to do this.
2. Edit the `NUM` text on the top-left corner by editing again the layer. Use the full text representation of the number (ONE for 1, FIVE for 5 etc). Use capital letters for this word.
3. Edit the `N` text in the middle. Use the number you are representing (1, 5 etc).
4. Attach the AR code you have generated that represents the number of the banknote to both sides of the banknote. It should be the same AR code twice, one on the left and one on the right. 

Print Banknotes
---------------
You can print bills as images. The images are available under `documents/Money Bills/Bills (PNG)`.When printing A4 paper change the scale to `45%` and then with a scissor cut the banknote.

Ensure that the printed banknotes are two-sided, since Baxter may not be able to distinguish which side is the one containing the AR codes, having both sides printed will work. 