# Overview  

<table class="table pricing"> 
      <tbody> 
        <tr> 
          <td><a href="#win">Windows</a></td> 
          <td>16x16, 24x24, 32x32, 48x48, 256x256 </td> 
        </tr> 
        <tr> 
          <td><a href="#mac">Mac OS X</a></td> 
          <td>16x16, 32x32, 64x64, 128x128, 256x256, 512x512, 1024x1024<br></td> 
        </tr> 
        <tr> 
          <td><a href="#linux">Linux</a></td> 
          <td>16x16, 24x24,&nbsp;48x48, and 96x96<br></td> 
        </tr> 
        <tr> 
          <td><a href="#ios6">iOS 6</a></td> 
          <td>29x29, 50x50, 57x57, 58x58, 72x72, 100x100, 114x114, 144x144, 1024x1024</td> 
        </tr> 
        <tr> 
          <td><a href="#ios8">iOS 8</a></td> 
          <td>29x29, 40x40, 58x58, 60x60, 76x76, 80x80, 120x120, 152x152, 180x180, 1024x1024</td> 
        </tr> 
        <tr> 
          <td><a href="#android">Android L</a></td> 
          <td>24x24, 48x48, 192x192, 512x512</td> 
        </tr> 
        <tr> 
          <td><a href="#winphone">Windows&nbsp;Phone</a></td> 
          <td>62x62, 99x99, 173x173, 200x200</td> 
        </tr> 
      </tbody> 
    </table>


## windows  
https://docs.microsoft.com/en-us/windows/win32/uxguide/vis-icons  

Size requirements
General

Pay special attention to high visibility icons, such as main application icons, file icons that can appear in Windows Explorer, and icons appearing in the Start Menu or on the desktop.  

Application icons and Control Panel items: The full set includes 16x16, 32x32, 48x48, and 256x256 (code scales between 32 and 256). The .ico file format is required. For Classic Mode, the full set is 16x16, 24x24, 32x32, 48x48 and 64x64.  

List item icon options: Use live thumbnails or file icons of the file type (for example, .doc); full set.
Toolbar icons: 16x16, 24x24, 32x32. Note that toolbar icons are always flat, not 3D, even at the 32x32 size.
Dialog and wizard icons: 32x32 and 48x48.  

Overlays: Core shell code (for example, a shortcut) 10x10 (for 16x16), 16x16 (for 32x32), 24x24 (for 48x48), 128x128 (for 256x256). Note that some of these are slightly smaller but are close to this size, depending on shape and optical balance.  

Quick Launch area: Icons will scale down from 48x48 in Alt+Tab dynamic overlays, but for a more crisp version, add a 40x40 to .ico file.  

Balloon icons: 32x32 and 40x40.  
Additional sizes: These are useful to have on hand as resources to make other files (for example, annotations, toolbar strips, overlays, high dpi, and special cases): 128x128, 96x96, 64x64, 40x40, 24x24, 22x22, 14x14, 10x10, and 8x8. You can use .ico, .png, .bmp, or other file formats, depending on code in that area.

## Macos  

https://developer.apple.com/design/human-interface-guidelines/macos/icons-and-images/app-icon/

<table>
<thead>
<tr>
  <th>Icon size (@1x)</th>
  <th>Icon size (@2x)</th>
</tr>
</thead>
<tbody>
<tr>
  <td>512px × 512px (512pt × 512pt @1x)</td>
  <td>1024px × 1024px (512pt × 512pt @2x)</td>
</tr>
<tr>
  <td>256px × 256px (256pt × 256pt @1x)</td>
  <td>512px × 512px (256pt × 256pt @2x)</td>
</tr>
<tr>
  <td>128px × 128px (128pt × 128pt @1x)</td>
  <td>256px × 256px (128pt × 128pt @2x)</td>
</tr>
<tr>
  <td>32px × 32px (32pt × 32pt @1x)</td>
  <td>64px × 64px (32pt × 32pt @2x)</td>
</tr>
<tr>
  <td>16px × 16px (16pt × 16pt @1x)</td>
  <td>32px × 32px (16pt × 16pt @2x)</td>
</tr>
</tbody>
</table>

other resources:  

https://icons8.com/articles/choosing-the-right-size-and-format-for-icons/  

https://wiki.archlinux.org/index.php/Icons  

https://github.com/therecipe/qt/wiki/Setting-the-Application-Icon#windows  

https://wiki.archlinux.org/index.php/Desktop_entries