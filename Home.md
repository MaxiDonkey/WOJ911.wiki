unit uMainClient;

interface

uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ComCtrls, ExtCtrls, UClientServer, XPMan, uSvrCom;

const
  HEAP_FILENAME = 'Heap.dat';

type
  TMainClient = class(TForm)
    Label1: TLabel;
    Label2: TLabel;
    Label3: TLabel;
    Panel2: TPanel;
    EditHost: TEdit;
    EditNickName: TEdit;
    EditClientPort: TEdit;
    StatusBar1: TStatusBar;
    ChatListBox: TListBox;
    Panel1: TPanel;
    ChatMemo: TMemo;
    LblClient: TLabel;
    Shape1: TShape;
    PnlFooter: TPanel;
    EditChat: TEdit;
    Shape2: TShape;
    LblSend: TLabel;
    RemaindingTime: TLabel;
    Label4: TLabel;
    Shape3: TShape;
    Label5: TLabel;
    Shape4: TShape;
    Label6: TLabel;
    Shape5: TShape;
    StartTimer: TTimer;
    procedure StartTimerTimer(Sender: TObject);
    procedure FormShow(Sender: TObject);
    procedure LblSendClick(Sender: TObject);
    procedure LblClientClick(Sender: TObject);
    procedure LblClientMouseEnter(Sender: TObject);
    procedure LblClientMouseLeave(Sender: TObject);
    procedure FormCreate(Sender: TObject);
    procedure EditNickNameChange(Sender: TObject);
    procedure EditClientPortChange(Sender: TObject);
    procedure EditChatKeyPress(Sender: TObject; var Key: Char);
  private
    procedure SetActiv;
    procedure SetInactiv;
    procedure SetStateStr(Msg: string);
    procedure DoSendMessage;
  public
    procedure UpdateForm;
    procedure StopChat;
  published
    procedure DoConnect(Sender: TObject);
    procedure SendPacket(Sender: TObject);
    procedure HeapDisplay(Sender: TObject);
    procedure Echo(Sender: TObject);
  end;

resourcestring
  SNOT_CONNECTED = 'Not Connected';

var
  MainClient : TMainClient;
  Connection : TClientServer;
  HeapSender : TFIFOHeap;
  Despot     : TDespot;

implementation

{$R *.dfm}

procedure HeapInitialize;
begin
  HeapSender := TFIFOHeap.Create;
  if FileExists( HEAP_FILENAME ) then begin
    HeapSender.LoadFromFile( HEAP_FILENAME );
    DeleteFile( HEAP_FILENAME );
  end;
end;

procedure HeapFinalize;
begin
  if HeapSender.Count > 0 then HeapSender.SaveToFile( HEAP_FILENAME );
  HeapSender.Free;
end;

procedure TMainClient.DoConnect(Sender: TObject);
var
  ConnectionFailed : Boolean;
begin
  ConnectionFailed := True;
  if EditNickName.Text = EmptyStr then begin
    MessageDlg('Set a nickname', mtInformation, [mbOK], 0);
    Exit;
  end;

  if Connection.Connected and not Connection.ClientOrServer then begin
    MessageDlg('Already connected !', mtError, [mbOK], 0);
    Exit;
  end;

  Connection.SetHostPort( EditHost.Text, StrToInt(EditClientPort.Text) );
  try
    try
      if Connection.Connected then Connection.DisconnectClient
      else Connection.ConnectClient;
      ConnectionFailed := False;
    except
      on E:Exception do SetStateStr('Inatteignable server... Retry in a few seconds');
    end;

  finally
    Connection.Failure := ConnectionFailed;
    UpdateForm;
  end;
end;

procedure TMainClient.DoSendMessage;
begin
  if not Connection.Connected or (EditChat.Text = EmptyStr) then Exit;

  Connection.SendMsg( EditChat.Text );
  EditChat.Text := EmptyStr;
end;

procedure TMainClient.EditChatKeyPress(Sender: TObject; var Key: Char);
begin
  if (ord(key) = 13) and PnlFooter.Visible then LblSend.OnClick(Self);
end;

procedure TMainClient.EditClientPortChange(Sender: TObject);
begin
  EditClientPort.Text := IntToStr(StrToIntDef(EditClientPort.Text, 23785));
end;

procedure TMainClient.EditNickNameChange(Sender: TObject);
begin
  Connection.SetNickName(EditNickName.Text);
end;

procedure TMainClient.FormCreate(Sender: TObject);
begin
  Connection := TClientServer.Create;
  with Connection do begin
    SetMemo(ChatMemo);
    SetListBox(ChatListBox);
    SetStatusBar(StatusBar1);
    SetNickName(EditNickName.Text);
    SetRemaindingTime(RemaindingTime);
    SetRemainderMethod(DoConnect);
    SetHeap(HeapSender);
  end;
  SetStateStr( SNOT_CONNECTED );
end;

procedure TMainClient.FormShow(Sender: TObject);
begin
  PnlFooter.Visible := False;
  StartTimer.Enabled := True;
end;

procedure TMainClient.SetActiv;
begin
  EditHost.ReadOnly       := True;
  EditNickName.ReadOnly   := True;
  EditClientPort.ReadOnly := True;
  PnlFooter.Visible       := True;
  LblClient.Caption       := 'Disconnect';
  MainClient.Caption      := 'WOJ TCP Client (test) : Connected to the Server';
  Application.ProcessMessages;
end;

procedure TMainClient.SetInactiv;
begin
  EditHost.ReadOnly       := False;
  EditNickName.Enabled    := True;
  EditClientPort.ReadOnly := False;
  LblClient.Caption       := 'Connect';
  PnlFooter.Visible       := False;
  MainClient.Caption      := 'WOJ TCP Client (test)';
  Application.ProcessMessages;
end;

procedure TMainClient.SetStateStr(Msg: string);
begin
  StatusBar1.Panels[0].Text := Msg;
end;

procedure TMainClient.StopChat;
begin
  try
    try
      Connection.DisconnectClient;
    except
    end;
  finally
    SetInactiv;
    SetStateStr( SNOT_CONNECTED );
  end;
end;

procedure TMainClient.UpdateForm;
begin
  try
    if Connection.Connected then SetActiv
    else SetInactiv;
  except
  end;
end;

procedure TMainClient.LblClientMouseLeave(Sender: TObject);
begin
  TLabel(Sender).Transparent := True;
end;

procedure TMainClient.LblClientMouseEnter(Sender: TObject);
begin
  TLabel(Sender).Transparent := False;
end;

procedure TMainClient.LblClientClick(Sender: TObject);
begin
  DoConnect(Self);
end;

procedure TMainClient.LblSendClick(Sender: TObject);
begin
  DoSendMessage;
end;

{ - TESTS DIVISION - }

function MakePacket:TRecInnerMsg;
begin
  Result := NewRecord(CreateGuid, Connection.NickName, Integer(pi_echo), GetTickCount,
  '{ "ITime":"2018-01-11T10:37:32Z", "IEvent":"kill", "more":"informations maximum 16K" } ');
end;

function MakeEcho:TRecInnerMsg;
begin
  Result := NewRecord(CreateGuid, Connection.NickName, Integer(pi_echo), GetTickCount,
  '{ "Echo":"Wait return" } ');
end;

procedure TMainClient.SendPacket(Sender: TObject);
var
  Item : TRecInnerMsg;
begin
  Item := MakePacket;
  if not Connection.Connected then DoConnect(Self);
  try
    HeapSender.Stack( Item );
    if Connection.Connected then begin
      Connection.SendMsg( Format('#C%s', [TrameEncode( Item )]));
      ChatMemo.Lines.Add( Format('Send to server > %s', [TrameEncodeEx(Item)]) );
    end else
      ChatMemo.Lines.Add( Format('Save to heap > %s', [TrameEncodeEx(Item)]) );
  except
    on E:Exception do SetStateStr(E.Message);
  end;
end;

procedure TMainClient.HeapDisplay(Sender: TObject);
begin
  with ChatMemo.Lines do
    if HeapSender.Count > 0
      then Add( Format('Heap(%d) > '#13#10'%s', [HeapSender.Count, HeapSender.Text]) )
      else Add( 'Heap > empty' );
end;

procedure TMainClient.Echo(Sender: TObject);
var
  Item : TRecInnerMsg;
begin
  Item := MakeEcho;
  if not Connection.Connected then DoConnect(Self);
  try
    if Connection.Connected then begin
      Connection.SendMsg( Format('#E%s', [TrameEncode( Item )]));
      ChatMemo.Lines.Add( Format('Send to server > %s', [TrameEncodeEx(Item)]) );
    end;
  except
    on E:Exception do SetStateStr(E.Message);
  end;
end;

procedure TMainClient.StartTimerTimer(Sender: TObject);
begin
  StartTimer.Enabled := False;
  Despot := TDespot.Create(Connection);
end;

initialization
  HeapInitialize;
finalization
  HeapFinalize;
end.
