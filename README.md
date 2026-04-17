<?xml version="1.0" encoding="utf-8" ?>
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="EcoLand.Views.Pages.Project.ProjectList"
             xmlns:models="clr-namespace:EcoLand.Models"
             xmlns:templates="clr-namespace:EcoLand.Views.Pages.Project.Templates"
             xmlns:viewModels="clr-namespace:EcoLand.ViewModels"
             Title="{Binding TotalCount, StringFormat='{0:N0} Dự án'}">
    <ScrollView>
    <Grid RowDefinitions="auto,*" >

        <VerticalStackLayout>
            <Border Margin="15,15,15,0"
                StrokeShape="15"
                VerticalOptions="Start"
                Stroke="{DynamicResource Gray200}"
                Background="{AppThemeBinding Light={DynamicResource White},Dark={DynamicResource Gray600}}">

                    <SearchBar Grid.Row="0"
                        Placeholder="Tìm kiếm dự án..."
                        Text="{Binding SearchText}"
                        SearchCommand="{Binding SearchCommand}" />

            </Border>


            <StackLayout VerticalOptions="Center"
                     HorizontalOptions="Center"
                     ZIndex="1000"
                     >
                <ActivityIndicator x:Name="Loading"
                               Color="{DynamicResource Primary}"
                               HeightRequest="50"
                               IsRunning="{Binding IsBusy}"
                               IsVisible="{Binding IsBusy}"
                               VerticalOptions="Center"
                               HorizontalOptions="Center" />
            </StackLayout>
            <CollectionView x:Name="ProjectMainList"
                        Grid.Row="1"
                        Margin="15"
                        ItemsSource="{Binding ProjectList}"
                        SelectionChanged="OnSelectionChanged"
                        SelectionMode="Single"
                        RemainingItemsThreshold="1"
                        RemainingItemsThresholdReachedCommand="{Binding LoadmoreData}"
                        EmptyView="Chưa có dự án nào">
                <CollectionView.ItemsLayout>
                    <LinearItemsLayout ItemSpacing="10"
                                   Orientation="Vertical" />
                </CollectionView.ItemsLayout>
                <CollectionView.ItemTemplate>
                    <DataTemplate>
                        <templates:Listing>
                            <VisualStateManager.VisualStateGroups>
                                <VisualStateGroup Name="CommonStates">
                                    <VisualState Name="Normal" />
                                    <VisualState Name="Selected">
                                        <VisualState.Setters>
                                            <Setter Property="BackgroundColor"
                                                Value="Transparent" />
                                        </VisualState.Setters>
                                    </VisualState>
                                </VisualStateGroup>
                            </VisualStateManager.VisualStateGroups>
                        </templates:Listing>
                    </DataTemplate>
                </CollectionView.ItemTemplate>
            </CollectionView>
            
            
            <BoxView HeightRequest="0.1"
                     Color="Gray"
                     Margin="15,0"/>

                    <!-- Phân trang 

                <HorizontalStackLayout HorizontalOptions="Center">

                <Border BackgroundColor="#38A00F" StrokeShape="RoundRectangle 5" WidthRequest="50" HeightRequest="50" Margin="2.5">
                    <Button Text="1" />
                </Border>

                <Border StrokeShape="RoundRectangle 5" WidthRequest="50" HeightRequest="50" Margin="2.5">
                    <Button Text="2" BackgroundColor="White" TextColor="Black"/>
                </Border>


                <Border StrokeShape="RoundRectangle 5" WidthRequest="50" HeightRequest="50" Margin="2.5">
                    <Button Text="..." BackgroundColor="White" TextColor="Black"/>

                </Border>

                <Border StrokeShape="RoundRectangle 5" WidthRequest="50" HeightRequest="50" Margin="2.5">
                    <Button Text="237" BackgroundColor="White" TextColor="Black"
                            MinimumWidthRequest="50" HorizontalOptions="Start" Padding="10,0" />   
                </Border>


            </HorizontalStackLayout>
            
            -->

                <!-- Mua bán nhà đất(navigation qua trang tìm kiếm nhà đất) -->
            
                <Border Stroke="LightGray"
                        StrokeShape="RoundRectangle 10"
                        Padding="10"
                        BackgroundColor="White"
                        Margin="15" 
                        >
                    
                    <Grid RowDefinitions="auto,2,auto">

                        <Label Text="Mua bán nhà đất"
                               FontSize="18"
                               TextColor="Black"
                               Margin="15,10"
                               FontAttributes="Bold"/>

                        <BoxView HeightRequest="0.1"
                                 Grid.Row="1"
                                 Margin="15"
                                 Color="Gray"/>
                        
                        <!-- Các lựa chọn -->

                        <StackLayout Grid.Row="2"
                                     x:Name="SellHome"
                                     >

                            <Label Text="Hà Nội (6.249)" 
                                    BackgroundColor="White"
                                    TextColor="Black"
                                    HorizontalOptions="Start"
                                   Margin="15,5"
                                   FontSize="16"/>

                            <Label Text="Hồ Chí Minh (2.583)"
                                    Background="White"
                                    HorizontalOptions="Start"
                                    TextColor="Black"
                                    Margin="15,5"
                                    FontSize="16"/>

                            <Label Text="Đà Nẵng (653)"
                                    BackgroundColor="White"
                                    HorizontalOptions="Start"
                                    TextColor="Black"
                                    Margin="15,5"
                                    FontSize="16"/>

                            <Label Text="Đồng Nai (589)"
                                    BackgroundColor="White"
                                    HorizontalOptions="Start"
                                    TextColor="Black"
                                    Margin="15,5"
                                    FontSize="16"/>

                            <Label Text="Bình Dương (479)"
                                    BackgroundColor="White"
                                    HorizontalOptions="Start"
                                    TextColor="Black"
                                    Margin="15,5"
                                    FontSize="16"/>

                            <Label Text="Hải Phòng (150)"
                                    BackgroundColor="White"
                                    HorizontalOptions="Start"
                                    TextColor="#38A00F"
                                    Margin="15,5"
                                    FontSize="16"/>
                            
                        </StackLayout>
                        
                    </Grid>
                    
                    
                </Border>
            
            <!-- Tin tức được quan tâm(navigation qua trang tin tức) -->

                <Border StrokeShape="RoundRectangle 10"
                        Margin="15">

                    <Grid RowDefinitions="auto,2,auto">

                        <Label Text="Tin tức được quan tâm"
                               FontAttributes="Bold"
                               FontSize="18"
                               Margin="15,10"/>

                        <BoxView HeightRequest="0.1"
                                 Grid.Row="1"
                                 Color="Gray"
                                 Margin="15"/>

                        <StackLayout Grid.Row="2">
                            
                            <Grid ColumnDefinitions="auto,*">

                                <Border StrokeShape="Ellipse"
                                        BackgroundColor="#38A00F"
                                        WidthRequest="24"
                                        HeightRequest="24"
                                        HorizontalOptions="Start"
                                        VerticalOptions="Center"
                                        Margin="15,5,5,5"
                                        >
                                    <Label Text="1"
                                           HorizontalOptions="Center"
                                           VerticalOptions="Center"
                                           HorizontalTextAlignment="Center"
                                           VerticalTextAlignment="Center"
                                           TextColor="White"
                                           FontSize="12"/>  
                                </Border>

                                    <Label Grid.Column="1" 
                                       Text="Xu hướng dịch chuyển nhà ở tại Hà Nội từ trung tâm ra vùng ven"
                                       Margin="1,10,15,15"
                                       FontSize="16"
                                       HorizontalOptions="Start"
                                           VerticalOptions="Center"/>

                                
                            </Grid>


                            <BoxView HeightRequest="0.1"
                                     Color="Gray"
                                     Margin="15,0"
                                        />

                            <Grid ColumnDefinitions="auto,*">

                                <Border StrokeShape="Ellipse"
                                        BackgroundColor="#38A00F"
                                        WidthRequest="24"
                                        HeightRequest="24"
                                        HorizontalOptions="Center"
                                        VerticalOptions="Center"
                                        Margin="15,5,5,5"
                                        >
                                    <Label Text="2"
                                           HorizontalOptions="Center"
                                           VerticalOptions="Center"
                                           HorizontalTextAlignment="Center"
                                           VerticalTextAlignment="Center"
                                           TextColor="White"
                                           FontSize="12"/>  
                                </Border>

                                <Label Grid.Column="1" 
                                       Text="Thị trường bất động sản chững lại, thời điểm sàng lọc và nâng cao chất lượng nghề môi giới"
                                       Margin="1,10,15,15"
                                       FontSize="16"
                                       HorizontalOptions="Start"/>  

                            </Grid>

                            <BoxView HeightRequest="0.1"
                                         Color="Gray"
                                         Margin="15,0"/>

                            <Grid ColumnDefinitions="auto,*">

                                <Border StrokeShape="Ellipse"
                                        BackgroundColor="#38A00F"
                                        WidthRequest="24"
                                        HeightRequest="24"
                                        HorizontalOptions="Center"
                                        VerticalOptions="Center"
                                        Margin="15,5,5,5">
                                    <Label Text="3"
                                           HorizontalOptions="Center"
                                           VerticalOptions="Center"
                                           HorizontalTextAlignment="Center"
                                           VerticalTextAlignment="Center"
                                           TextColor="White"
                                           FontSize="12"/>
                                </Border>

                                <Label Grid.Column="1"
                                       Text="Quý I/2026, chung cư dẫn dắt thị trường, đất nền biến động mạnh."
                                       Margin="1,10,15,15"
                                       FontSize="16"
                                       HorizontalOptions="Start"/>

                            </Grid>


                            <BoxView HeightRequest="0.1"
                                         Color="Gray"
                                         Margin="15,0"/>

                            <Grid ColumnDefinitions="auto,*">

                                <Border StrokeShape="Ellipse"
                                        BackgroundColor="#38A00F"
                                        HorizontalOptions="Center"
                                        VerticalOptions="Center"
                                        WidthRequest="24"
                                        HeightRequest="24"
                                        Margin="15,5,5,5">

                                    <Label Text="4"
                                           HorizontalOptions="Center"
                                           VerticalOptions="Center"
                                           HorizontalTextAlignment="Center"
                                           VerticalTextAlignment="Center"
                                           TextColor="White"
                                           FontSize="12"/>
                                    
                                </Border>

                                <Label Grid.Column="1"
                                       Text="Thị trường bước vào giai đoạn điều chỉnh, mở ra cơ hội thuận lợi cho người mua nhà có nhu cầu ở thực"
                                       Margin="1,10,15,15"
                                       FontSize="16"
                                       HorizontalOptions="Start"/>

                            </Grid>

                            <BoxView HeightRequest="0.1"
                                     Color="Gray"
                                     Margin="15,0"/>

                            <Grid ColumnDefinitions="auto,*">

                                <Border StrokeShape="Ellipse"
                                        BackgroundColor="#38A00F"
                                        WidthRequest="24"
                                        HeightRequest="24"
                                        VerticalOptions="Center"
                                        HorizontalOptions="Center"
                                        Margin="15,5,5,5">

                                    <Label Text="5"
                                           HorizontalOptions="Center"
                                           VerticalOptions="Center"
                                           HorizontalTextAlignment="Center"
                                           VerticalTextAlignment="Center"
                                           TextColor="White"
                                           FontSize="12"/>

                                </Border>

                                <Label Grid.Column="1"
                                       Text="Dự án nhà ở xã hội trị giá 3.000 tỷ đồng tại Bắc Ninh đang bước vào giai đoạn hoàn thiện, chuẩn bị c"
                                       Margin="1,10,15,15"
                                       FontSize="16"
                                       HorizontalOptions="Start"/>


                            </Grid>


                        </StackLayout>

                    </Grid>
                    
                </Border>
            

            <!-- Logo App -->
                <Image Source="logolandtoday3.png"
                   HeightRequest="80"
                   HorizontalOptions="Center"/>

            <!-- Tên -->
                <Label Text="CÔNG TY CP TẬP ĐOÀN CÔNG NGHỆ REALTECH"
                   FontSize="16"
                   FontAttributes="Bold"
                   TextColor="Black"
                   Margin="15,0"/>
            
            <!-- Địa chỉ -->

                <Label Text="Toà nhà HPC LandMark 105, Tố Hữu, La Khê, Hà Đông, Hà Nội"
                   FontSize="14"
                   TextColor="Black"
                   Margin="15,0"/>
            
            <!-- Mail -->

                <Label Text="ceo@nhadat24h.net"
                   FontSize="14"
                   TextColor="black"
                   Margin="15,0"/>

            <!-- Sđt -->

                <Button Text="Hotline: 0982.180.807"
                    BackgroundColor="#2AAA1A"
                    TextColor="White"
                    Padding="10,5"
                    HorizontalOptions="Start"
                    HeightRequest="36"
                    Margin="15,15,15,0"
                        Clicked="OnCallClicked"/>

            <!-- Mục hỗ trợ khách hàng -->

                <Border StrokeShape="RoundRectangle 10"
                        Background="White"
                        Margin="15"
                        StrokeThickness="0">
                    
                    <Grid RowDefinitions="auto,2,auto" >

                        <Label Text="HỖ TRỢ KHÁCH HÀNG"
                               Margin="0,0,0,10"
                               FontSize="18"
                               FontAttributes="Bold">
                            
                            <Label.GestureRecognizers>
                                <TapGestureRecognizer Tapped="OnToggleSection1Clicked"/>
                            </Label.GestureRecognizers>
                            
                        </Label>

                        <BoxView HeightRequest="0.1"
                                 Color="Gray"
                                 Grid.Row="1"/>


                        <!-- Các lựa chọn -->
                        <StackLayout Grid.Row="2"
                                     x:Name="SupportSection"
                                     VerticalOptions="Center"
                                     IsVisible="False">

                            <Button Text="Về chúng tôi"
                                   TextColor="Black"
                                   FontSize="16"
                                   Background="Transparent"
                                   HorizontalOptions="Start"/>

                            <Button Text="Bảng giá đăng tin"
                                    TextColor="Black"
                                    FontSize="16"
                                    Background="Transparent"
                                    HorizontalOptions="Start"/>

                            <Button Text="Câu hỏi thường gặp"
                                    TextColor="Black"
                                    FontSize="16"
                                    Background="Transparent"
                                    HorizontalOptions="Start"/>

                            <Button Text="Góp ý báo lỗi"
                                    TextColor="Black"
                                    BackgroundColor="Transparent"
                                    HorizontalOptions="Start"/>

                            <Button Text="SiteMap"
                                    TextColor="Black"
                                    BackgroundColor="Transparent"
                                    HorizontalOptions="Start"/>

                        </StackLayout>
                        
                        
                    </Grid>

                </Border>
            
            <!-- Mục quy định chính sách -->
                <Border StrokeShape="RoundRectangle 10"
                    Background="White"
                    Margin="15,0"
                    StrokeThickness="0">

                    <Grid RowDefinitions="auto,2,auto">

                        <Label Text="QUY ĐỊNH, CHÍNH SÁCH"
                               Margin="0,0,0,10"
                               FontSize="18"
                               FontAttributes="Bold">

                            <Label.GestureRecognizers>
                                <TapGestureRecognizer Tapped="OnToggleSection2Clicked"/>
                            </Label.GestureRecognizers>
                            
                        </Label>

                        <BoxView HeightRequest="0.1"
                                 Color="Gray"
                                 Grid.Row="1"/>
                        
                        <!-- Các lựa chọn -->

                        <StackLayout Grid.Row="2"
                                     x:Name="PolicySection"
                                     IsVisible="False"
                                     VerticalOptions="Center">

                            <Button Text="Quy định đăng tin"
                                    TextColor="Black"
                                    Background="Transparent"
                                    HorizontalOptions="Start"
                                    FontSize="16"/>

                            <Button Text="Quy chế hoạt động"
                                    TextColor="Black"
                                    BackgroundColor="Transparent"
                                    HorizontalOptions="Start"
                                    FontSize="16"/>

                            <Button Text="Điều khoản thoả thuận"
                                    TextColor="Black"
                                    Background="Transparent"
                                    HorizontalOptions="Start"
                                    FontSize="16"/>

                            <Button Text="Chính sách bảo mật"
                                    TextColor="Black"
                                    Background="Transparent"
                                    HorizontalOptions="Start"
                                    FontSize="16"/>

                            <Button Text="Giải quyết khiếu nại"
                                    TextColor="Black"
                                    BackgroundColor="Transparent"
                                    HorizontalOptions="Start"
                                    FontSize="16"/>

                        </StackLayout>
                                             
                    </Grid>
         
                </Border>
            
            <!-- Tải về -->

                <Label Text="TẢI NGAY ỨNG DỤNG TẠI:" 
                       FontSize="18"
                       Margin="15,15,15,0"/>

                <Grid ColumnDefinitions="*,*">

                    <ImageButton Source="https://landtoday.vn/assets/image/googleplay.png"
                           Margin="15" Clicked="OnDownloadByGooglePlayClicked"/>

                    <ImageButton Grid.Column="1" Source="https://landtoday.vn/assets/image/appstore.png"
                           Margin="15" Clicked="OnDownloadByAppStoreClicked"/>
                    
                    
                </Grid>

                <BoxView HeightRequest="0.1"
                     Color="Gray"
                     Margin="15,0"/>

            </VerticalStackLayout>

        
    </Grid>
    </ScrollView>
</ContentPage>
