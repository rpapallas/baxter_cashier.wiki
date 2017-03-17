This section is about the money bills that are used in the project. Banknotes are used between Baxter and the customer to establish a payment. This project works with defined banknotes (fake banknotes).

<table>
 <tr>
   <td>
    <img src="https://github.com/papallas/baxter_cashier/blob/camera-robot-calibration/documents/Money%20Bills/Bills%20(PNG)/five_bill.png" alt="Five Bill" width="200">
   </td>
   <td>
    <img src="https://github.com/papallas/baxter_cashier/blob/camera-robot-calibration/documents/Money%20Bills/Bills%20(PNG)/one_bill.png" alt="One Bill" width="200">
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

Print bills
---------------
You can print bills as images. The images are available under `documents/Money Bills/Bills (PNG)`.When printing A4 paper change the scale to `45%` and then with a scissor cut the banknote.