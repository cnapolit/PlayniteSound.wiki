# Playing & Pausing
Similar to the ExtraMetadataLoader, Sounds has a content control to manage the state of the music.
<br>In fact, the control was created with the main intent of mediating behavior between the two plugins.

Creating an instance of this control is pretty straight forward:

Once established, sending commands through the control can be done via the . Below is an example of Play & Mute buttons dictating the behavior of the VideoLoaderControl & :
```xaml
<ContentControl x:Name="Sounds_Handler" />
<ToggleButtonEx x:Name="PlayButton" 
                  Style="{DynamicResource PlayButton}"
                  IsChecked="{Binding ElementName=Sounds_Handler, Path=Content.VideoIsPaused, Mode=TwoWay, FallbackValue={StaticResource False}}"
                  Command="{Binding ElementName=ExtraMetadataLoader_VideoLoaderControl_NoControls_Sound, Path=Content.VideoPlayCommand}" />
<CheckBoxEx x:Name="MuteButton"
              Style="{DynamicResource MuteButton}"
              IsChecked="{Binding ElementName=ExtraMetadataLoader_VideoLoaderControl_NoControls_Sound,
                          Path=Content.IsPlayerMuted,
                          Mode=TwoWay,
                          FallbackValue={StaticResource True}}"
              Command="{Binding ElementName=Sounds_Handler,
                        Path=Content.VideoMutedCommand}" CommandParameter="{Binding ElementName=MuteButton, Path=IsChecked}"/>
```
# Updating the Plugin with the UI State
# Integrating Plugin UI Sounds
This functionality I expect few themes to implement/maintain.It's unorthodox, finicky, and _potentially_ prone to breaking after Playnite updates.
<br>However, if Themes want to enable full dynamic control over the audio with all the bells & whistles of the Plugin; this is currently the only way to do it.




