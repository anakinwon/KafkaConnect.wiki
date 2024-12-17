




```
USE [db_adm]
GO


/****** Object:  Table [dbo].[ADM_ALRM_MSG]    Script Date: 2024-12-17 오전 8:25:44 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

DROP TABLE [dbo].[ADM_ALRM_MSG];

CREATE TABLE [dbo].[ADM_ALRM_MSG](
	[ALRM_NO] [int]  NOT NULL,
	[ALRM_KNCD] [varchar](10) NOT NULL,
	[MSG_TMPLAT_USE_YN] [char](1) NOT NULL,
	[MSG_TMPLAT_NO] [int] NOT NULL,
	[ALRM_SJ_NM] [varchar](50) NOT NULL,
	[ALRM_CTNTS] [varchar](2000) NOT NULL,
	[ALRM_CYCL_NO] [varchar](20) NOT NULL,
	[IMDTL_SNDNG_YN] [varchar](1) NOT NULL,
	[ALRM_TST_YN] [varchar](1) NOT NULL,
	[BLK_CNT] [int] NOT NULL,
	[CRTR_ID] [varchar](20) NOT NULL,
	[CREAT_DTM] [datetime] NOT NULL,
	[UPUSR_ID] [varchar](20) NOT NULL,
	[UPDT_DTM] [datetime] NOT NULL,
 CONSTRAINT [ADM_ALRM_MSG_PK] PRIMARY KEY CLUSTERED 
(
	[ALRM_NO] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[ADM_ALRM_MSG] ADD  DEFAULT ('N') FOR [MSG_TMPLAT_USE_YN]
GO

ALTER TABLE [dbo].[ADM_ALRM_MSG] ADD  DEFAULT ('N') FOR [IMDTL_SNDNG_YN]
GO

ALTER TABLE [dbo].[ADM_ALRM_MSG] ADD  DEFAULT ('N') FOR [ALRM_TST_YN]
GO

ALTER TABLE [dbo].[ADM_ALRM_MSG] ADD  DEFAULT ((1000)) FOR [BLK_CNT]
GO

ALTER TABLE [dbo].[ADM_ALRM_MSG] ADD  DEFAULT ('ADMIN') FOR [CRTR_ID]
GO

ALTER TABLE [dbo].[ADM_ALRM_MSG] ADD  DEFAULT (getdate()) FOR [CREAT_DTM]
GO

ALTER TABLE [dbo].[ADM_ALRM_MSG] ADD  DEFAULT ('ADMIN') FOR [UPUSR_ID]
GO

ALTER TABLE [dbo].[ADM_ALRM_MSG] ADD  DEFAULT (getdate()) FOR [UPDT_DTM]
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람번호' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'ALRM_NO'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람종류코드' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'ALRM_KNCD'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'메시지템플릿사용여부' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'MSG_TMPLAT_USE_YN'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'메시지템플릿번호' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'MSG_TMPLAT_NO'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람제목명' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'ALRM_SJ_NM'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람내용' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'ALRM_CTNTS'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람주기번호' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'ALRM_CYCL_NO'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'즉시발송여부' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'IMDTL_SNDNG_YN'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람테스트여부' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'ALRM_TST_YN'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'벌크건수' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'BLK_CNT'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'생성자ID' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'CRTR_ID'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'생성일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'CREAT_DTM'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'수정자ID' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'UPUSR_ID'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'수정일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'UPDT_DTM'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람메시지' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG'
GO


DROP TABLE [dbo].[ADM_ALRM_MSG_HST] ;

CREATE TABLE [dbo].[ADM_ALRM_MSG_HST](
	[ALRM_NO] [int] NOT NULL,
	[USR_NO] [int] NOT NULL,
	[ALRM_SNDNG_DTM] [datetime2](7) NOT NULL,
	[ALRM_SJ_NM] [varchar](50) NOT NULL,
	[ALRM_CTNTS] [varchar](2000) NOT NULL,
	[ALRM_SNDNG_YN] [char](1) NOT NULL,
	[SNDNG_ERR_NO] [int] NULL,
	[SNDNG_ERR_CTNTS] [varchar](2000) NULL,
	[DVC_ID] [varchar](100) NOT NULL,
	[CRTR_ID] [varchar](20) NOT NULL,
	[CREAT_DTM] [datetime] NOT NULL,
	[UPUSR_ID] [varchar](20) NOT NULL,
	[UPDT_DTM] [datetime] NOT NULL,
 CONSTRAINT [ADM_ALRM_MSG_HST_PK] PRIMARY KEY CLUSTERED 
(
	[ALRM_NO] ASC,
	[USR_NO] ASC,
	[ALRM_SNDNG_DTM] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[ADM_ALRM_MSG_HST] ADD  DEFAULT ('Y') FOR [ALRM_SNDNG_YN]
GO

ALTER TABLE [dbo].[ADM_ALRM_MSG_HST] ADD  DEFAULT ('ADMIN') FOR [CRTR_ID]
GO

ALTER TABLE [dbo].[ADM_ALRM_MSG_HST] ADD  DEFAULT (getdate()) FOR [CREAT_DTM]
GO

ALTER TABLE [dbo].[ADM_ALRM_MSG_HST] ADD  DEFAULT ('ADMIN') FOR [UPUSR_ID]
GO

ALTER TABLE [dbo].[ADM_ALRM_MSG_HST] ADD  DEFAULT (getdate()) FOR [UPDT_DTM]
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람번호' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST', @level2type=N'COLUMN',@level2name=N'ALRM_NO'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'사용자번호' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST', @level2type=N'COLUMN',@level2name=N'USR_NO'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람발송일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST', @level2type=N'COLUMN',@level2name=N'ALRM_SNDNG_DTM'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람제목명' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST', @level2type=N'COLUMN',@level2name=N'ALRM_SJ_NM'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람내용' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST', @level2type=N'COLUMN',@level2name=N'ALRM_CTNTS'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람발송여부' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST', @level2type=N'COLUMN',@level2name=N'ALRM_SNDNG_YN'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'발송오류번호' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST', @level2type=N'COLUMN',@level2name=N'SNDNG_ERR_NO'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'발송오류내용' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST', @level2type=N'COLUMN',@level2name=N'SNDNG_ERR_CTNTS'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'기기ID' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST', @level2type=N'COLUMN',@level2name=N'DVC_ID'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'생성자ID' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST', @level2type=N'COLUMN',@level2name=N'CRTR_ID'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'생성일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST', @level2type=N'COLUMN',@level2name=N'CREAT_DTM'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'수정자ID' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST', @level2type=N'COLUMN',@level2name=N'UPUSR_ID'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'수정일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST', @level2type=N'COLUMN',@level2name=N'UPDT_DTM'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람메시지이력' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_MSG_HST'
GO


DROP TABLE [dbo].[ADM_ALRM_RESULT] ;

CREATE TABLE [dbo].[ADM_ALRM_RESULT](
	[ALRM_NO] [int] NOT NULL,
	[END_YN] [char](1) NOT NULL,
	[ALRM_BGN_DTM] [datetime2](7) NOT NULL,
	[ALRM_END_DTM] [datetime2](7) NOT NULL,
	[TRNSMIS_SUCCES_CNT] [int] NULL,
	[TRNSMIS_FAILR_CNT] [int] NULL,
	[CRTR_ID] [varchar](20) NOT NULL,
	[CREAT_DTM] [datetime] NOT NULL,
	[UPUSR_ID] [varchar](20) NOT NULL,
	[UPDT_DTM] [datetime] NOT NULL,
 CONSTRAINT [ADM_ALRM_RESULT_PK] PRIMARY KEY CLUSTERED 
(
	[ALRM_NO] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[ADM_ALRM_RESULT] ADD  DEFAULT (getdate()) FOR [ALRM_BGN_DTM]
GO

ALTER TABLE [dbo].[ADM_ALRM_RESULT] ADD  DEFAULT (CONVERT([datetime],'9999-12-31 23:59:59.997')) FOR [ALRM_END_DTM]
GO

ALTER TABLE [dbo].[ADM_ALRM_RESULT] ADD  DEFAULT ('ADMIN') FOR [CRTR_ID]
GO

ALTER TABLE [dbo].[ADM_ALRM_RESULT] ADD  DEFAULT (getdate()) FOR [CREAT_DTM]
GO

ALTER TABLE [dbo].[ADM_ALRM_RESULT] ADD  DEFAULT ('ADMIN') FOR [UPUSR_ID]
GO

ALTER TABLE [dbo].[ADM_ALRM_RESULT] ADD  DEFAULT (getdate()) FOR [UPDT_DTM]
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람번호' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_RESULT', @level2type=N'COLUMN',@level2name=N'ALRM_NO'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'종료여부' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_RESULT', @level2type=N'COLUMN',@level2name=N'END_YN'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람시작일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_RESULT', @level2type=N'COLUMN',@level2name=N'ALRM_BGN_DTM'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람종료일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_RESULT', @level2type=N'COLUMN',@level2name=N'ALRM_END_DTM'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'전송성공건수' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_RESULT', @level2type=N'COLUMN',@level2name=N'TRNSMIS_SUCCES_CNT'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'전송실패건수' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_RESULT', @level2type=N'COLUMN',@level2name=N'TRNSMIS_FAILR_CNT'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'생성자ID' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_RESULT', @level2type=N'COLUMN',@level2name=N'CRTR_ID'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'생성일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_RESULT', @level2type=N'COLUMN',@level2name=N'CREAT_DTM'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'수정자ID' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_RESULT', @level2type=N'COLUMN',@level2name=N'UPUSR_ID'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'수정일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_RESULT', @level2type=N'COLUMN',@level2name=N'UPDT_DTM'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람결과' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_ALRM_RESULT'
GO












DROP TABLE [dbo].[ADM_TRGTER_ALRM_MSG];

CREATE TABLE [dbo].[ADM_TRGTER_ALRM_MSG](
	[ALRM_NO] [int] NOT NULL,
	[USR_NO] [int] NOT NULL,
	[ALRM_CTNTS] [varchar](2000) NOT NULL,
	[SNDNG_TGT_YN] [char](1) NOT NULL,
	[SUCCES_ERR_TPCD] [varchar](10) NULL,
	[DVC_ID] [varchar](100) NOT NULL,
	[CRTR_ID] [varchar](20) NOT NULL,
	[CREAT_DTM] [datetime] NOT NULL,
	[UPUSR_ID] [varchar](20) NOT NULL,
	[UPDT_DTM] [datetime] NOT NULL,
 CONSTRAINT [ADM_TRGTER_ALRM_MSG_PK] PRIMARY KEY CLUSTERED 
(
	[ALRM_NO] ASC,
	[USR_NO] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[ADM_TRGTER_ALRM_MSG] ADD  DEFAULT ('Y') FOR [SNDNG_TGT_YN]
GO

ALTER TABLE [dbo].[ADM_TRGTER_ALRM_MSG] ADD  DEFAULT ('ADMIN') FOR [CRTR_ID]
GO

ALTER TABLE [dbo].[ADM_TRGTER_ALRM_MSG] ADD  DEFAULT (getdate()) FOR [CREAT_DTM]
GO

ALTER TABLE [dbo].[ADM_TRGTER_ALRM_MSG] ADD  DEFAULT ('ADMIN') FOR [UPUSR_ID]
GO

ALTER TABLE [dbo].[ADM_TRGTER_ALRM_MSG] ADD  DEFAULT (getdate()) FOR [UPDT_DTM]
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람번호' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_TRGTER_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'ALRM_NO'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'사용자번호' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_TRGTER_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'USR_NO'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'알람내용' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_TRGTER_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'ALRM_CTNTS'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'발송대상여부' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_TRGTER_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'SNDNG_TGT_YN'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'성공오류유형코드' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_TRGTER_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'SUCCES_ERR_TPCD'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'기기ID' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_TRGTER_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'DVC_ID'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'생성자ID' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_TRGTER_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'CRTR_ID'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'생성일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_TRGTER_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'CREAT_DTM'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'수정자ID' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_TRGTER_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'UPUSR_ID'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'수정일시' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_TRGTER_ALRM_MSG', @level2type=N'COLUMN',@level2name=N'UPDT_DTM'
GO

EXEC sys.sp_addextendedproperty @name=N'MS_Description', @value=N'대상자알람메시지' , @level0type=N'SCHEMA',@level0name=N'dbo', @level1type=N'TABLE',@level1name=N'ADM_TRGTER_ALRM_MSG'
GO


```