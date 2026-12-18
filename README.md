def _get_video_stream_uuid(self, user_name):
    """
    Retrieves the UUID of a video streaming session started
    by the specified user.

    :param user_name: Username of the video stream initiator.
    :return: UUID of the video streaming session.
    """
    component = self.get_component(
        By.XPATH,
        self.build_xpath()
        .element(data_report_type="video-calls-video-streaming")
        .descendant()
        .element()
        .has_child.all_of(
            self.build_xpath()
            .element(
                data_role="EventOwner",
                exact_text=user_name
            ),
            self.build_xpath()
            .element(
                data_role="EventType",
                exact_text="Started video streaming session"
            )
        )
        .has_ancestor.none_of(
            self.build_xpath()
            .element(style_contains="display: none")
        )
        .child()
        .element(data_role="CallUuid")
    )

    return component.text.strip()