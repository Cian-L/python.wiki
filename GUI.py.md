
import wx
import os
import time
import search
 

class MyFrame(wx.Frame):

    def __init__(self):

        self.mySearch=search.Search()

        self.list1 = ["星期一","星期二","星期三","星期四","星期五"]

        self.list2 = ["第一节","第二节","第三节","第四节","第五节","第六节","第七节","第八节","第九节","第十节","第十一节","第十二节","第十三节","第十四节"]

        self.list3 = ["8:00-8:45","8:50-9:35","9:50-10:35","10:40-11:25","11:30-12:15","13:00-13:45","13:50-14:35","14:45-15:30","15:40-16:25","16:35-17:20","17:25-18:10","18:30-19:15","19:20-20:05","20:10-20:55"]

        self.list4 = list(self.mySearch.getAllClassNames())

        wx.Frame.__init__(self,None,title='课程表',size=(640,480))

        self.OkBtn = wx.Button(self,label='OK',pos=(535,5),size=(80,25))

        self.OkBtn.Bind(wx.EVT_BUTTON,self.ReadFile)

        self.FileName = wx.TextCtrl(self,value="./课程表.xlsx",pos=(5,5),size=(522,25),style=wx.TE_PROCESS_ENTER)

        self.FileName.Bind(wx.EVT_TEXT_ENTER,self.ReadFile)

        self.splitter = wx.SplitterWindow(parent=self, id=-1, pos=(5,35), size=(612,400))
        
        self.leftpanel = wx.Panel(self.splitter)
        
        self.rightpanel = wx.Panel(self.splitter)

        self.splitter.SplitVertically(self.leftpanel, self.rightpanel, 245)

        self.splitter.SetMinimumPaneSize(80)

        list_choice = [ "普通查询", "单独查询", "综合查询","修改课程表"]
        
        self.Button1 = wx.Button(self.leftpanel,label='按星期查询',pos=(5,35),size=(80,40))

        self.Button1.Bind(wx.EVT_BUTTON,self.choose1)

        self.Button2 = wx.Button(self.leftpanel,label='按节次查询',pos=(5,95),size=(80,40))

        self.Button2.Bind(wx.EVT_BUTTON,self.choose2)

        self.Button3 = wx.Button(self.leftpanel,label='按课程查询',pos=(5,155),size=(80,40))

        self.Button3.Bind(wx.EVT_BUTTON,self.choose3)

        self.Button4 = wx.Button(self.leftpanel,label='综合查询',pos=(5,215),size=(80,40))

        self.Button4.Bind(wx.EVT_BUTTON,self.choose4)

        self.Button5 = wx.Button(self.leftpanel,label='查询上课时间',pos=(5,275),size=(80,40))

        self.Button5.Bind(wx.EVT_BUTTON,self.choose5)

        self.show=wx.TextCtrl(self.rightpanel,-1,"欢迎使用课程表！\n",pos=(5,5),size=(350,390),style=wx.TE_MULTILINE)

        self.show.SetBackgroundColour("Black")

        self.show.SetForegroundColour("White")

        self.authors=wx.StaticText(self.leftpanel,label="作   者\n王   航\t景文冲\t高文杰\t苗世杰\n郭震雨\t王   畅\t马宏宇\t何   欢",pos=(4,340),size=(240,80),style=wx.TE_MULTILINE|wx.ALIGN_CENTER|wx.TRANSPARENT_WINDOW)

        self.List1=wx.ListBox()
        self.List2=wx.ListBox()
        self.List3=wx.ListBox()
        self.List4=wx.ListBox()
        self.List5=wx.ListBox()
        self.List6=wx.ListBox()
        self.compSearch=wx.TextCtrl()
        # self.compSearch.Bind(wx.EVT_TEXT_ENTER,self.select3)
        self.Button6=wx.Button()
        # self.Button6.Bind(wx.EVT_BUTTON,self.select3)
        # self.mySelect4=-1
        # self.mySelect5=-1
        


    def ReadFile(self,event):

        self.path = self.FileName.GetValue()

        if(os.path.exists(self.path)):

            if(os.path.isfile(self.path)):

                self.show.AppendText("您已成功导入文件，请选择下列操作！\n")

            else:

                self.show.AppendText("输入路径错误！请重新输入\n")
        else:

            self.show.AppendText("输入路径错误！请重新输入\n")

        self.mySearch=search.Search(self.path)

    def choose1(self,event):

        
        self.List1=wx.ListBox(self.leftpanel,-1,(120,40),(100, 120),self.list1,wx.LB_SINGLE)
        self.List1.Bind(wx.EVT_LISTBOX_DCLICK,self.select1)
        if(self.List2):
            self.List2.Destroy()
        if(self.List3):
            self.List3.Destroy()
        if(self.List4):
            self.List4.Destroy()
        if(self.List5):
            self.List5.Destroy()
        if(self.List6):
            self.List6.Destroy()
        if(self.compSearch):
            self.compSearch.Destroy()
        if(self.Button6):
            self.Button6.Destroy()
        # self.mySelect4=-1
        # self.mySelect5=-1


    def choose2(self,event):

        
        
        self.List2=wx.ListBox(self.leftpanel,-1,(120,40),(100, 255),self.list2,wx.LB_SINGLE)
        self.List2.Bind(wx.EVT_LISTBOX_DCLICK,self.select2)
        if(self.List1):
            self.List1.Destroy()
        if(self.List3):
            self.List3.Destroy()
        if(self.List4):
            self.List4.Destroy()
        if(self.List5):
            self.List5.Destroy()
        if(self.List6):
            self.List6.Destroy()
        if(self.compSearch):
            self.compSearch.Destroy()
        if(self.Button6):
            self.Button6.Destroy()
        # self.mySelect4=-1
        # self.mySelect5=-1

    def choose3(self,event):

        
        #list4中存储课程名
        num=17.5*(len(self.list4)+1)
        self.List3=wx.ListBox(self.leftpanel,-1,(120,40),(100, int(num)),self.list4,wx.LB_SINGLE)
        self.List3.Bind(wx.EVT_LISTBOX_DCLICK,self.select3)
        if(self.List2):
            self.List2.Destroy()
        if(self.List1):
            self.List1.Destroy()
        if(self.List4):
            self.List4.Destroy()
        if(self.List5):
            self.List5.Destroy()
        if(self.List6):
            self.List6.Destroy()
        if(self.compSearch):
            self.compSearch.Destroy()
        if(self.Button6):
            self.Button6.Destroy()
        # self.mySelect4=-1
        # self.mySelect5=-1
        

    def choose4(self,event):

        # self.List4=wx.ListBox(self.leftpanel,-1,(20,40),(100, 120),self.list1,wx.LB_SINGLE)
        # self.List5=wx.ListBox(self.leftpanel,-1,(20,180),(100, 120),self.list2,wx.LB_SINGLE)
        # self.List4.Bind(wx.EVT_LISTBOX_DCLICK,self.select4)
        # self.List5.Bind(wx.EVT_LISTBOX_DCLICK,self.select5)
        self.compSearch=wx.TextCtrl(self.leftpanel,value="",pos=(120,163),size=(100,24),style=wx.TE_PROCESS_ENTER|wx.TE_CENTER)
        self.compSearch.Bind(wx.EVT_TEXT_ENTER,self.select4)
        self.Button6=wx.Button(self.leftpanel,label='综合搜索',pos=(120,200),size=(100,24))
        self.Button6.Bind(wx.EVT_BUTTON,self.select4)
        if(self.List2):
            self.List2.Destroy()
        if(self.List3):
            self.List3.Destroy()
        if(self.List1):
            self.List1.Destroy()
        if(self.List6):
            self.List6.Destroy()
        # self.mySelect4=-1
        # self.mySelect5=-1

    def choose5(self,event):

        self.List6=wx.ListBox(self.leftpanel,-1,(120,40),(100, 255),self.list2,wx.LB_SINGLE)
        self.List6.Bind(wx.EVT_LISTBOX_DCLICK,self.select6)
        if(self.List2):
            self.List2.Destroy()
        if(self.List3):
            self.List3.Destroy()
        if(self.List4):
            self.List4.Destroy()
        if(self.List5):
            self.List5.Destroy()
        if(self.List1):
            self.List1.Destroy()
        if(self.compSearch):
            self.compSearch.Destroy()
        if(self.Button6):
            self.Button6.Destroy()
        # self.mySelect4=-1
        # self.mySelect5=-1

    
    def select1(self,event):
        # print(event.GetEventObject().GetSelection())
        # print(self.mySearch.searchday(event.GetEventObject().GetSelection()))
        day=event.GetEventObject().GetSelection()
        self.show.AppendText("按星期查询："+self.list1[day]+'\n')
        for item in self.mySearch.searchday(day+1):
            self.show.AppendText(item+'\n')
        self.show.AppendText("完成！"+'\n\n')
        pass

    def select2(self,event):
        # print(event.GetEventObject().GetSelection())
        time=event.GetEventObject().GetSelection()
        self.show.AppendText("按节次查询："+self.list2[time]+'\n')
        for item in self.mySearch.searchsection(self.list2[time]):
            self.show.AppendText(item+'\n')
        self.show.AppendText("完成！"+'\n\n')
        pass

    def select3(self,event):
        # print(event.GetEventObject().GetSelection())
        # name = self.className.GetValue()
        # self.show.AppendText("按课程查询："+name+'\n')
        # print(self.mySearch.searchclass(name))
        name=event.GetEventObject().GetSelection()
        self.show.AppendText("按课程查询："+self.list4[name]+'\n')
        for templist in self.mySearch.searchclass(self.list4[name]):
            for item in templist:
                self.show.AppendText(item+'\t')
            self.show.AppendText('\n')
        self.show.AppendText("完成！"+'\n\n')
        pass

    def select4(self,event):
        comp=self.compSearch.GetValue()
        for templist in self.mySearch.searchclass(comp):
            for item in templist:
                self.show.AppendText(item+'\t')
            self.show.AppendText('\n')
        for item in self.mySearch.searchsection(comp):
            self.show.AppendText(item+'\n')
        for item in self.mySearch.searchtime(comp):
            self.show.AppendText(item+'\n')
        try:
            comp=eval(comp)
        except (NameError,SyntaxError):
            self.show.AppendText("完成！"+'\n\n')
            return
        if comp in range(1,6):
            for item in self.mySearch.searchday(comp):
                self.show.AppendText(item+'\n')
        if comp in range(1,15):
            for item in self.mySearch.searchsection(self.list2[comp-1]):
                self.show.AppendText(item+'\n')
            for item in self.mySearch.searchtime(self.list2[comp-1]):
                self.show.AppendText(item+'\n')
        self.show.AppendText("完成！"+'\n\n')
        pass

    # def select4(self,event):
    #     # print(event.GetEventObject().GetSelection())
    #     self.mySelect4=event.GetEventObject().GetSelection()
    #     if self.mySelect5!=-1:
    #         self.printChoose4Result()
    #     pass

    # def select5(self,event):
    #     # print(event.GetEventObject().GetSelection())
    #     self.mySelect5=event.GetEventObject().GetSelection()
    #     if self.mySelect4!=-1:
    #         self.printChoose4Result()
    #     pass

    def select6(self,event):
        # print(event.GetEventObject().GetSelection())
        number=event.GetEventObject().GetSelection()
        self.show.AppendText("查询上课时间："+self.list2[number]+'\n')
        # self.show.AppendText(self.list3[number]+'\n')
        for item in self.mySearch.searchtime(self.list2[number]):
            self.show.AppendText(item+'\n')
        self.show.AppendText("完成！"+'\n\n')
        pass

    # def printChoose4Result(self):
    #     self.show.AppendText("综合查询："+self.list1[self.mySelect4]+"\t"+self.list2[self.mySelect5]+'\n')
    #     templist=self.mySearch.searchday(self.mySelect4+1)
    #     self.show.AppendText(templist[self.mySelect5]+'\n')
    #     self.show.AppendText("完成！"+'\n\n')





if __name__=='__main__':

    app = wx.App()

    frame = MyFrame()

    frame.Show()

    app.MainLoop()