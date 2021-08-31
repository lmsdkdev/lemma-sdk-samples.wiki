private static final String TAG = "InVideoBannerActivity";
    LMInBannerVideo inBannerVideo;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_in_banner_video);

        inBannerVideo = new LMInBannerVideo(this,"169","14687",new LMInBannerVideo.LMAdSize(300,250),"http://ads.lemmatechnologies.com/lemma/servad");
        inBannerVideo.setListener(new InBannerVideoListener());

        FrameLayout mLinerAdContainer = findViewById(R.id.ad_linear_container);
        LinearLayout.LayoutParams params = new LinearLayout.LayoutParams(
                LinearLayout.LayoutParams.MATCH_PARENT, LinearLayout.LayoutParams.MATCH_PARENT);

        mLinerAdContainer.addView(inBannerVideo, params);
        Button playBtn = findViewById(R.id.start);
        playBtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                inBannerVideo.loadAd();
            }
        });
    }